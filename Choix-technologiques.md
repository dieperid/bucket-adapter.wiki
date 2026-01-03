## Application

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

## Tests