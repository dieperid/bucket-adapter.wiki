## Application

### DotenvInitializer

| Élément                                                   | Implémentation                                                             | Détails et justification                                                                                                                                                                                                             |
| --------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Type de composant**                                     | `ApplicationContextInitializer<ConfigurableApplicationContext>`            | Permet d’intervenir **avant la création des beans Spring**, pour initialiser la configuration globale de l’application.                                                                                                              |
| **Chargement des variables**                              | Utilisation de `io.github.cdimascio.dotenv.Dotenv`                         | Lit un fichier `.env` et charge les variables manquantes sans interrompre l’application (`ignoreIfMissing`).                                                                                                                         |
| **Injection dans Spring**                                 | `System.setProperty(key, value)`                                           | Les variables sont définies comme propriétés système pour que **tous les beans Spring puissent y accéder** lors de leur instanciation (ex. `BucketAdapterFactory`, `AwsAdapterImpl`).                                                |
| **Sécurité**                                              | Masquage des valeurs sensibles (`KEY`, `SECRET`, `PASSWORD`) dans les logs | Permet de logger les variables chargées sans exposer de secrets, réduisant les risques de fuite dans les logs.                                                                                                                       |
| **Timing de chargement**                                  | Avant l’initialisation des beans Spring                                    | Garantit que les beans dépendant de la configuration (AWS credentials, bucket, région, provider) **ont accès aux bonnes valeurs dès leur construction**.                                                                             |
| **Intégration avec Spring Boot**                          | Passé à `SpringApplicationBuilder.initializers()` dans `main()`            | Permet de combiner le chargement du `.env` avec le cycle de démarrage Spring Boot, sans modifier la logique des beans existants.                                                                                                     |
| **Flexibilité environnementale**                          | Peut remplacer ou compléter les variables d’environnement Docker / système | Facilite le développement local, les tests et le déploiement sur différentes infrastructures, tout en garantissant que la configuration est disponible pour Spring.                                                                  |
| **Raison du rebuild nécessaire pour changer de provider** | Les valeurs du `.env` sont fixées au démarrage                             | Toute modification des variables AWS (ex. `PROVIDER_IMPL`) nécessite un **redémarrage complet de l’application**, car les beans (`AwsAdapterImpl`, `BucketAdapterFactory`) lisent ces valeurs **une seule fois à l’initialisation**. |

---

### BucketService

#### 1. Rôle de façade applicative

```java
@Service
public class BucketService {
```

La classe `BucketService` joue le rôle de façade applicative entre les contrôleurs REST et la couche d’accès au stockage. Elle centralise les opérations métier liées au bucket et masque les détails d’implémentation des adapters.

#### 2. Dépendance unique à la factory (découplage)

```java
private final BucketAdapterFactory factory;
```

Le service dépend uniquement de la factory et non des implémentations concrètes de `BucketAdapter`. Ce choix renforce le **faible couplage** et permet de modifier ou remplacer la stratégie d’accès au stockage sans impacter le service.

#### 3. Initialisation contrôlée via `@PostConstruct`

```java
@PostConstruct
void init() {
    this.adapter = factory.getAdapter();
}
```

L’annotation `@PostConstruct` est utilisée pour initialiser l’adapter **une seule fois**, après l’injection des dépendances par Spring. Ce mécanisme garantit que l’implémentation sélectionnée **est cohérente avec la configuration chargée au démarrage** et reste stable pendant tout le cycle de vie du service.

#### 4. Délégation explicite des opérations

```java
adapter.upload(local, remote);
```

Les méthodes du service délèguent directement les appels à l’adapter sélectionné. Cette approche respecte le principe de **responsabilité unique** : le service orchestre les appels sans implémenter la logique technique d’accès au bucket.

---

### BucketAdapterFactory

#### 1. Utilisation du pattern **Factory** et **Strategy**

```java
@Component
public class BucketAdapterFactory {
```

La classe `BucketAdapterFactory` utilise le pattern [Factory](https://refactoring.guru/design-patterns/factory-method), dont le rôle est de centraliser la logique de création et de sélection des implémentations de `BucketAdapter`. Ce choix permet d’isoler le code client des implémentations concrètes et de respecter le principe [Open/Closed (SOLID)](https://www.freecodecamp.org/news/open-closed-principle-solid-architecture-concept-explained/), facilitant l’ajout de nouveaux providers sans modification du code existant.

Le pattern [Strategy](https://refactoring.guru/design-patterns/strategy) est également utilisé, car chaque implémentation de `BucketAdapter` représente une stratégie différente d’accès à un système de stockage (AWS, Azure, GCP, etc.).

#### 2. Injection automatique des implémentations via Spring

```java
@Autowired
private Map<String, BucketAdapter> adapters;
```

Spring est utilisé pour injecter automatiquement l’ensemble des implémentations de `BucketAdapter`. Ce mécanisme facilite **l’extensibilité du système**, car l’ajout d’un nouvel adapter ne nécessite aucune modification de la factory.

#### 3. Sélection dynamique et gestion des erreurs

```java
BucketAdapter adapter = adapters.get(provider);
```

La sélection de l’implémentation est effectuée dynamiquement à partir de la configuration chargée au démarrage. En cas de fournisseur non supporté, une exception explicite est levée afin de signaler immédiatement une erreur de configuration.

---

### Implémentation des Adapters

#### Aws

| Élément                              | Implémentation                                                                            | Détails et justification                                                                                                                                                                                                                                                                                     |
| ------------------------------------ | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Architecture globale**             | Implémentation de `BucketAdapter`                                                         | L’adapter concrétise le pattern Strategy en fournissant une implémentation spécifique pour AWS S3, interchangeable avec d’autres fournisseurs sans impact sur le reste de l’application.                                                                                                                     |
| **Double constructeur**              | Constructeur public sans argument + constructeur paramétré                                | Le constructeur public est utilisé par Spring pour l’instanciation en production et centralise la création des dépendances AWS. Le constructeur paramétré, volontairement non public, est destiné aux tests unitaires afin d’injecter des dépendances mockées et de s’affranchir de la configuration réelle. |
| **Création du `S3Client`**           | Factory statique interne                                                                  | Le client S3 est créé via une méthode dédiée afin d’isoler la logique de configuration (région, credentials) et de garantir une configuration cohérente pour toute l’instance.                                                                                                                               |
| **Gestion du `S3Presigner`**         | `Supplier<S3Presigner>`                                                                   | Le presigner est créé à la demande via un `Supplier`, ce qui permet une instanciation paresseuse, une meilleure gestion du cycle de vie et une compatibilité avec [`try-with-resources`](https://www.geeksforgeeks.org/java/try-with-resources-feature-in-java/).                                            |
| **Cycle de vie des ressources**      | Création et fermeture par appel                                                           | Chaque URL pré-signée utilise une instance dédiée de `S3Presigner`, évitant le partage d’état mutable et les problèmes de concurrence.                                                                                                                                                                       |
| **Gestion des erreurs techniques**   | Encapsulation des `S3Exception`                                                           | Les exceptions du SDK AWS sont converties en exceptions métier afin de découpler le code applicatif de la technologie sous-jacente et de faciliter le traitement des erreurs au niveau REST.                                                                                                                 |
| **Exceptions métier spécialisées**   | `BucketOperationException`, `BucketObjectNotFoundException`, `InvalidBucketPathException` | Ces exceptions permettent de distinguer clairement les erreurs d’opération, de validation et d’existence de ressources, améliorant la lisibilité et la maintenabilité du code.                                                                                                                               |
| **Validation des entrées**           | Méthodes privées dédiées                                                                  | Les paramètres sont validés avant tout appel AWS pour éviter les requêtes inutiles, sécuriser les opérations sensibles et produire des messages d’erreur explicites.                                                                                                                                         |
| **Suppression récursive**            | Utilisation de préfixes S3                                                                | La suppression récursive est implémentée via la notion de préfixe S3, respectant le modèle objet de S3 et permettant une suppression cohérente des ressources.                                                                                                                                               |
| **Configuration AWS**                | Variables d’environnement et propriétés système                                           | La configuration est résolue dynamiquement en fonction de l’environnement d’exécution, rendant l’adapter compatible avec Docker, CI/CD et exécution locale.                                                                                                                                                  |
| **Profil Spring**                    | `@Profile("!test")`                                                                       | L’adapter est explicitement exclu du contexte de test afin d’éviter les appels réels à AWS et de garantir des tests unitaires rapides et déterministes.                                                                                                                                                      |
| **Indépendance vis-à-vis de Spring** | Configuration partiellement hors Spring                                                   | Les composants AWS sont créés manuellement afin de limiter la dépendance au framework et de conserver un contrôle explicite sur la configuration et le cycle de vie.                                                                                                                                         |

#### GCP

...

#### Azure

...

## Tests

### BucketAdapterApplication

| Élément                                | Implémentation                               | Détails et justification                                                                                                                                        |
| -------------------------------------- | -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Profil actif**                       | `@ActiveProfiles("test")`                    | Active un profil dédié aux tests afin d’exclure les composants sensibles (ex. AWS) et d’utiliser des configurations spécifiques aux tests.                      |
| **Mock de bean Spring**                | `@MockitoBean BucketAdapterFactory`          | Remplace le bean réel par un mock Mockito directement dans le contexte Spring, évitant toute logique réelle de sélection d’adapter.                             |
| **Isolation des dépendances externes** | Mock du `BucketAdapter`                      | Le `BucketAdapter` retourné est un mock, ce qui empêche tout appel à un fournisseur réel (AWS, filesystem, etc.).                                               |
| **Configuration du comportement**      | `when(factory.getAdapter()).thenReturn(...)` | Permet de contrôler explicitement le comportement du bean mocké et de garantir un démarrage du contexte sans dépendances non configurées.                       |
| **Découplage test / production**       | Utilisation combinée de profils et de mocks  | Garantit que le code de production (AWS, factory réelle) n’est jamais exécuté pendant les tests.                                                                |

---

### Implémentation des Adapters

#### Aws

| Élément                                        | Implémentation                                                                 | Détails et justification                                                                                                                           |
| ---------------------------------------------- | ------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mocking des dépendances**                    | `@Mock S3Client` et `@Mock S3Presigner`                                        | Les clients AWS sont mockés pour éviter toute communication réseau réelle et pour contrôler précisément le comportement des méthodes.              |
| **Injection des mocks**                        | `@InjectMocks AwsAdapterImpl adapter`                                          | Permet d’injecter automatiquement les mocks dans l’adapter, simplifiant la configuration des tests.                                                |
| **Usage de `Supplier<S3Presigner>`**           | `Supplier<S3Presigner> presignerSupplier = () -> s3Presigner;`                 | Permet de fournir le presigner mocké à l’adapter. Cela reflète exactement la logique de production tout en restant entièrement testable.           |
| **Initialisation manuelle dans `@BeforeEach`** | `adapter = new AwsAdapterImpl(s3Client, bucketName, presignerSupplier);`       | Garantit que chaque test part d’une instance propre avec des mocks correctement injectés.                                                          |
| **Gestion des ressources temporaires**         | `Files.createTempFile` et `Files.createTempDirectory`                          | Les fichiers et dossiers temporaires permettent de tester les méthodes `upload`, `download` et `update` sans dépendre du système de fichiers réel. |
| **Nettoyage après chaque test**                | `Files.deleteIfExists(...); closeable.close();`                                | Assure que les fichiers temporaires sont supprimés et que les mocks sont fermés pour éviter les effets de bord entre tests.                        |
| **Isolation complète**                         | Chaque test fonctionne avec un adapter isolé et des mocks                      | Permet de tester chaque méthode indépendamment, sans appel réel à AWS et sans dépendance à l’environnement.                                        |
| **Assertions et contrôle des interactions**    | `assertThrows`, `assertDoesNotThrow`, `verify`                                 | Vérifie à la fois les comportements attendus et que certaines méthodes du client AWS sont appelées correctement ou pas du tout.                    |
| **Testabilité renforcée**                      | Constructeur paramétré de `AwsAdapterImpl`                                     | L’injection explicite des dépendances (client, bucket, supplier) rend l’adapter entièrement testable sans toucher à la configuration Spring.       |
| **Simulation de cas d’erreur**                 | Mocks configurés pour lever `S3Exception` ou retourner des valeurs spécifiques | Permet de tester les branches de gestion des exceptions (`BucketOperationException`, `BucketObjectNotFoundException`) sans infrastructure réelle.  |

#### GCP

...

#### Azure

...