# Fiche : Architecture logicielle avancée (Spring)

Examen : lundi 04/01, 08h30-10h30, salle 1.4. Fiche tirée des cours et ateliers de M. Zayani et des deux sujets 2025-26 (classes GLID). ⭐ = question posée dans au moins un de ces sujets.

## 1. Architecture logicielle

**Définition.** Manière dont les parties d'un logiciel sont organisées et interconnectées : couches, composants, rôles, communication.

⭐ **Avantages (en citer trois)**
- Maintenance simplifiée : les modifications sont localisées.
- Réutilisabilité : un module sert dans d'autres projets.
- Testabilité : chaque couche se teste seule.
- Aussi : clarté, évolutivité, interopérabilité.

⭐ **Pourquoi séparer les responsabilités ?** Réduire le couplage et augmenter la cohésion ; modifier une partie sans casser les autres ; répartir le travail dans l'équipe.

⭐ **Logique métier et logique de présentation**

| Métier : le QUOI | Présentation : le COMMENT |
|---|---|
| Données et règles du domaine | Affichage et réaction aux actions de l'utilisateur |
| Ne connaît pas l'interface | S'appuie sur le métier, jamais l'inverse |
| Ex. : calculer une moyenne, dire si admis | Ex. : afficher en console, Swing ou Web |

⭐ **Une architecture MVC est-elle obligatoirement 3-tiers ?** Non.
- MVC organise surtout la partie **présentation** : modèle, vue, contrôleur.
- Le 3-tiers découpe **toute l'application** : présentation, métier, accès aux données.
- Une application MVC peut tenir sur un seul niveau, par exemple Swing sans base de données. Les deux se combinent souvent, comme dans Spring Boot.

**Les modèles à reconnaître**

| Modèle | Idée clé |
|---|---|
| MVC | Modèle, vue, contrôleur |
| MVP | Vue passive, le Presenter est l'unique intermédiaire |
| MVVM | Data binding entre vue et ViewModel |
| CBA | Composants indépendants (React) |
| Multicouche | Chaque couche parle seulement à sa voisine |
| Clean | Le métier ne dépend pas des détails techniques |
| SOA | Services indépendants communiquant par réseau (SOAP, REST) |
| Microservices | Services plus petits, autonomes, déployables séparément |
| MOA | Messages asynchrones (JMS, Kafka) |

## 2. Maven

**Rôle.** Gérer les dépendances et automatiser la construction : compilation, test, packaging, déploiement. Tout est décrit dans `pom.xml`. Principe : convention plutôt que configuration.

⭐ **Décrire le projet** « gestion-stock », groupe « dev » de l'entreprise « soft », version 1.0.0 :

```xml
<groupId>soft.dev</groupId>
<artifactId>gestion-stock</artifactId>
<version>1.0.0</version>
<packaging>jar</packaging>
```

⭐ **Trois dépendances pour ce projet** (Web + MVC + base de données) :
- `spring-boot-starter-web` : Spring MVC et Tomcat embarqué
- `spring-boot-starter-data-jpa` : JPA, Hibernate, transactions
- `spring-boot-starter-thymeleaf` : les vues
- Aussi : `mysql-connector-j` (pilote), `spring-boot-starter-validation`

⭐ **Dépendance ou plugin ?**
- **Dépendance** : bibliothèque externe dont le **projet** a besoin. Ex. : JUnit.
- **Plugin** : outil qui étend **Maven** et ajoute des tâches à la construction. Ex. : `tomcat7-maven-plugin`, lancé par `mvn tomcat7:run`.

**Scopes**

| Scope | Disponible | Dans le livrable ? |
|---|---|---|
| `compile` (défaut) | Partout | Oui |
| `test` | Tests | Non |
| `provided` | Partout, puis fourni par le serveur | Non |
| `runtime` | Exécution et tests (pilote MySQL) | Oui |

**Cycle de vie.** validate → compile → test → package → install (dépôt local) → deploy (dépôt distant). Lancer une phase lance toutes les précédentes.

**Dépôts.** Maven cherche d'abord dans le dépôt local (`.m2/repository`), puis télécharge depuis le dépôt central.

## 3. Spring et Spring Boot

**Framework ou librairie ?** Avec une librairie, ton code appelle la librairie. Avec un framework, c'est le framework qui contrôle l'exécution.

⭐ **Présenter Spring Boot.** Extension de Spring, apparue en 2014, qui le simplifie sans le remplacer :
- auto-configuration selon les dépendances présentes ;
- starters : paquets de dépendances prêts à l'emploi ;
- serveur embarqué (Tomcat par défaut) ;
- convention over configuration : valeurs par défaut modifiables dans `application.properties`.

⭐ **Architecture adoptée par Spring Boot.** Multicouche : Controller → Service → Repository → base de données. La couche web suit MVC.

## 4. IoC et injection de dépendances

⭐ **Spring IoC (Inversion of Control).** Ce n'est plus le développeur mais le conteneur Spring qui crée les objets (**beans**), gère leur cycle de vie et injecte leurs dépendances.
Avantages : couplage réduit, tests plus faciles, code plus souple.

⭐ **Injection de dépendances (DI).** C'est la façon d'appliquer l'IoC. Une dépendance est un objet dont une classe a besoin. Au lieu de le créer avec `new`, Spring le fournit au démarrage de l'application.

⭐ **Conditions pour que l'injection réussisse**
1. La classe à injecter est un bean : `@Component`, `@Service`, `@Repository`, `@Controller` ou méthode `@Bean`.
2. La classe qui reçoit est aussi un bean. Sinon, utiliser `context.getBean(...)`.
3. L'emplacement est indiqué par `@Autowired` (constructeur, setter ou attribut).
4. Le bean correspond au type demandé, de préférence une interface.
5. Le bean est dans un package scanné : celui de la classe principale ou un sous-package, sinon `@ComponentScan`.

```java
@Service
public class CategorieService {
    private final CategorieRepository repo;

    @Autowired
    public CategorieService(CategorieRepository repo) {
        this.repo = repo;
    }
}
```

**Annotations**

| Annotation | Rôle |
|---|---|
| `@Component` | Bean générique |
| ⭐ `@Service` | Bean de la couche métier |
| `@Repository` | Bean de la couche d'accès aux données |
| `@Controller` | Bean web, retourne un nom de vue |
| `@RestController` | Bean web, retourne des données (JSON) |
| `@Configuration` + `@Bean` | Déclarer des beans par méthodes Java |
| ⭐ `@ComponentScan` | Indique les packages où chercher les beans |
| `@SpringBootApplication` | Classe principale : active le conteneur, l'auto-configuration et le scan |

## 5. Persistance

⭐ **Persistance.** Capacité à conserver les données après l'arrêt du programme (base de données, fichiers). Exemples de composants : Hibernate, Spring Data JPA, EntityManager.

⭐ **Le tableau à 4 points : une phrase par élément**

| Élément | Description |
|---|---|
| **DAO** | Objet qui regroupe le code d'accès aux données et l'isole du métier |
| **ORM** | Correspondance automatique entre objets et tables relationnelles |
| **JDBC** | API Java standard de bas niveau pour exécuter du SQL via un driver |
| **JPA** | Spécification Java de l'ORM : interfaces et annotations, sans implémentation |
| **Hibernate** | Implémentation de JPA, utilisée par défaut par Spring Boot |
| **Repository** | Interface d'accès aux données dont Spring Data génère l'implémentation |
| **JpaRepository** | Interface de Spring Data JPA à étendre : CRUD, pagination et tri fournis |
| **EntityManager** | Interface JPA qui gère les entités : `persist`, `find`, `merge`, `remove`, `createQuery` |
| **@Entity** | Déclare une classe persistante, associée à une table |
| **@Transient** | Attribut ignoré par la persistance, donc sans colonne |
| **@Query** | Requête JPQL ou SQL écrite sur une méthode de repository |
| **FetchType.EAGER** | Charge la collection liée en même temps que l'entité. LAZY la charge à la demande |

**Phrase pour les relier.** Spring Data JPA s'appuie sur JPA, implémentée par Hibernate, qui utilise JDBC pour parler à la base.

**Une entité exige** `@Entity`, un attribut `@Id` et un constructeur sans argument.

```java
@Entity
public class Categorie {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @NotNull
    @Size(min = 2, max = 50)
    private String code;

    private String description;

    @OneToMany(mappedBy = "categorie")
    private Collection<Produit> produits = new ArrayList<>();

    public Categorie() {}
    // getters et setters
}
```

⭐ **Méthode requête (query method).** Spring Data génère la requête à partir du **nom** de la méthode, sans SQL.

```java
public interface CategorieRepository extends JpaRepository<Categorie, Long> {
    List<Categorie> findByCode(String code);

    @Query("select c from Categorie c where c.description like :x")
    List<Categorie> chercher(@Param("x") String motif);
}
```

En JPQL, on écrit le nom de la **classe** et de ses **attributs**, pas ceux de la table.

**EntityManager ou Spring Data ?** EntityManager donne un contrôle total mais demande du code répétitif. Spring Data demande peu de code et offre un peu moins de contrôle.

**Relations.** Le côté maître porte la clé étrangère, l'autre porte `mappedBy`.

| Relation | Maître | Autre côté |
|---|---|---|
| 1-1 | `@OneToOne` | `@OneToOne(mappedBy=...)` |
| 1-N | `@ManyToOne` (côté N) | `@OneToMany(mappedBy=...)` |
| N-N | `@ManyToMany`, table de jointure | `@ManyToMany(mappedBy=...)` |

**Cascade.** Propage une opération aux entités liées : PERSIST, MERGE, REMOVE, ALL.

**Héritage**

| Stratégie | Tables |
|---|---|
| `@MappedSuperclass` | Aucune pour la classe mère |
| `SINGLE_TABLE` (défaut) | Une seule, avec une colonne discriminante |
| `JOINED` | Une par classe, reliées par la clé primaire |
| `TABLE_PER_CLASS` | Une par classe concrète, avec tous les champs |

**`ddl-auto`.** `create` recrée les tables, `create-drop` les supprime aussi à l'arrêt, `update` met à jour sans perte, `validate` vérifie seulement.

## 6. Spring MVC et Thymeleaf

⭐ **SSR (Server-Side Rendering).** Le serveur construit la page HTML complète et l'envoie au navigateur. Ex. : Thymeleaf.
Limites : charge du serveur, rechargement de page à chaque action, interface moins réactive.

⭐ **Rôle de Thymeleaf.** Moteur de templates : il joue la **vue**. Il fusionne le HTML et les données du `Model` côté serveur.

⭐ **Insertion d'un objet en MVC, étape par étape**
1. GET `/categorie/form` : le contrôleur met un objet vide dans le `Model` et retourne la vue du formulaire.
2. L'utilisateur remplit et envoie en POST vers `/categorie/save`.
3. Spring remplit l'objet `Categorie` avec les champs du formulaire.
4. Le contrôleur appelle `repo.save(...)`, qui insère en base.
5. Le contrôleur retourne une vue ou une redirection.

⭐ **Contrôleur d'insertion : à savoir écrire de mémoire (2 à 2,5 points)**

```java
package web;

@Controller
@RequestMapping("/categorie")
public class CategorieController {
    @Autowired
    private CategorieRepository repo;

    @RequestMapping(value = "/index", method = RequestMethod.GET)
    public String index(Model model) {
        model.addAttribute("categories", repo.findAll());
        return "categories";
    }

    @RequestMapping(value = "/form", method = RequestMethod.GET)
    public String form(Model model) {
        model.addAttribute("categorie", new Categorie());
        return "formCategorie";
    }

    @RequestMapping(value = "/save", method = RequestMethod.POST)
    public String save(@Valid Categorie categorie, BindingResult result) {
        if (result.hasErrors())
            return "formCategorie";
        repo.save(categorie);
        return "redirect:/categorie/index";
    }
}
```

Le package `web` est en dehors de `soft.dev` : dans un vrai projet, il faut soit un package `soft.dev.web`, soit `@ComponentScan`.

⭐ **Template : liste des catégories**

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<body>
<table>
  <tr><th>ID</th><th>Code</th><th>Description</th></tr>
  <tr th:each="c : ${categories}">
    <td th:text="${c.id}"></td>
    <td th:text="${c.code}"></td>
    <td th:text="${c.description}"></td>
  </tr>
</table>
</body>
</html>
```

**Formulaire**

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<body>
<form th:action="@{/categorie/save}" method="post" th:object="${categorie}">
  <input type="text" th:field="*{code}"/>
  <span th:errors="*{code}"></span>
  <input type="text" th:field="*{description}"/>
  <button type="submit">Enregistrer</button>
</form>
</body>
</html>
```

⭐ **Automatiser la validation, étape par étape**
1. Ajouter la dépendance `spring-boot-starter-validation`.
2. Annoter l'entité : `@NotNull`, `@Size`, `@DecimalMin`.
3. Dans le contrôleur : `@Valid` devant l'objet, suivi **immédiatement** de `BindingResult`.
4. Si `result.hasErrors()`, retourner le formulaire.
5. Afficher les erreurs avec `th:errors`.

**Syntaxe Thymeleaf.** `${...}` attribut du Model, `*{...}` propriété de l'objet du formulaire, `@{...}` URL.

## 7. REST

| Méthode HTTP | Annotation | Action |
|---|---|---|
| GET | `@GetMapping` | Lire |
| POST | `@PostMapping` | Ajouter |
| PUT | `@PutMapping` | Modifier |
| DELETE | `@DeleteMapping` | Supprimer |

- `@PathVariable` : valeur dans le chemin, `/produits/3`.
- `@RequestParam` : valeur dans la requête, `?page=1`.
- `@RequestBody` : objet envoyé dans le corps, en JSON.
- `@JsonIgnore` : évite la boucle infinie d'une relation bidirectionnelle.
- Erreur 406 : le format demandé dans `Accept` n'est pas supporté.

## 8. Spring Security

HTTP est **stateless** : les requêtes sont indépendantes. Deux façons de se souvenir de l'utilisateur :

| | Stateful | Stateless |
|---|---|---|
| Support | Session en mémoire du serveur | Jeton JWT, pas de session |
| Le client renvoie | Cookie `JSESSIONID` | En-tête `Authorization` + jeton |
| Attaque vue en cours | CSRF, contrée par un jeton CSRF | XSS (vol du jeton), limité par un cookie `HttpOnly` |
| Plusieurs serveurs | Difficile : sessions à partager | Adapté |

- **Authentification** : qui es-tu ? **Autorisation** : qu'as-tu le droit de faire ?
- **JWT** : header, payload (dont le rôle), signature.
- **Configuration** : classe `SecurityConfig` avec un bean `SecurityFilterChain`.
- **Rôles** : `@Secured({"ROLE_ADMIN"})` sur une méthode.

## 9. Pièges

- JPA est une **spécification**, Hibernate une **implémentation**. Spring Data JPA est une surcouche, pas une implémentation de JPA.
- LAZY est le défaut des **collections**. `@ManyToOne` et `@OneToOne` sont EAGER par défaut.
- Le cours dit que Spring Data génère l'implémentation « à la compilation ». En pratique, c'est classiquement au **démarrage** de l'application.
- Les sujets écrivent « Hiberante » et « @Transcient » : ce sont Hibernate et `@Transient`.

## 10. Teste-toi sans regarder

1. Donne trois avantages d'une architecture logicielle.
2. MVC est-il obligatoirement 3-tiers ?
3. Dépendance ou plugin : quelle différence ?
4. Cite les conditions d'une injection réussie.
5. Relie JDBC, JPA, Hibernate et Spring Data JPA en une phrase.
6. Que fait `findByCode` et qui écrit la requête ?
7. Écris le contrôleur d'insertion en 10 minutes.
8. Écris le tableau Thymeleaf en 5 minutes.
9. Cite les cinq étapes de la validation.
10. Session ou JWT : lequel pour plusieurs serveurs, et pourquoi ?
