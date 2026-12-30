# Corrigé : examen Architecture logicielle, sujet « Soir »

Sujet du 13/01/2026, 3e année GLID, 2 h, **documents et PC non autorisés**. Corrigé proposé à partir du cours et des ateliers : ce n'est pas le corrigé officiel de l'enseignant.

## Exercice 1 : Généralités (4 points)

**1. Deux intérêts de la séparation des responsabilités (1 pt)**

- **Faciliter la maintenance** : chaque couche a un rôle précis, donc une modification reste localisée et risque moins de casser le reste.
- **Réduire le couplage et augmenter la cohésion** : on peut changer l'interface, par exemple passer de la console au Web, sans toucher à la logique métier.

Autres réponses possibles : tests séparés, réutilisation, répartition du travail dans l'équipe.

**2. Notion de persistance et deux exemples de composants (1,5 pt)**

La **persistance** est la capacité à conserver les données après l'arrêt du programme, contrairement aux variables en mémoire vive. Elle permet de les stocker et de les récupérer durablement : base de données, fichiers.

Deux exemples de composants :

- **Hibernate** : framework ORM qui implémente JPA.
- **Spring Data JPA** : fournit des repositories prêts à l'emploi, comme `JpaRepository`.

On peut aussi citer JDBC, EntityManager ou un DAO.

**3. L'approche SSR et deux limites (1,5 pt)**

SSR signifie **Server-Side Rendering**. Le serveur construit la page HTML complète, avec les données, puis l'envoie au navigateur qui l'affiche. Exemple : Spring MVC avec Thymeleaf. L'approche opposée est le CSR (Client-Side Rendering), où le navigateur construit la page à partir de données reçues d'une API REST.

Deux limites :

- **Charge du serveur** : il doit générer une page à chaque requête.
- **Interface moins fluide** : une action demande en général un aller-retour et un rechargement de la page.

## Exercice 2 : Spring Boot (8 points)

**1. Présenter Spring Boot (1 pt)**

Spring Boot est une extension du framework Spring, apparue en 2014. Il ne remplace pas Spring : il simplifie sa configuration et le démarrage des projets, grâce à :

- l'**auto-configuration** selon les dépendances présentes ;
- les **starters**, des paquets de dépendances prédéfinis ;
- un **serveur embarqué**, Tomcat par défaut ;
- le principe **convention over configuration**.

**2. Description des éléments (4 pts, soit 0,5 par élément)**

| N° | Élément | Description |
|---|---|---|
| 1 | DAO | Data Access Object : objet qui regroupe le code d'accès aux données et l'isole de la logique métier |
| 2 | ORM | Object Relational Mapping : correspondance automatique entre les objets et les tables d'une base relationnelle |
| 3 | Hibernate | Framework ORM qui implémente JPA, utilisé par défaut par Spring Boot |
| 4 | @Query | Annotation placée sur une méthode de repository pour écrire sa propre requête, en JPQL ou en SQL natif |
| 5 | @ComponentScan | Annotation qui indique à Spring les packages où chercher les beans |
| 6 | @Service | Annotation qui déclare une classe comme bean de la couche métier |
| 7 | EntityManager | Interface JPA qui manipule les entités : persist, find, merge, remove, createQuery |
| 8 | @Transient | Annotation qui indique qu'un attribut ne doit pas être enregistré dans la base |

Le sujet écrit « Hiberante » et « @Transcient » : il s'agit de Hibernate et de `@Transient`.

**3. Définir le concept de « Spring IoC » (1 pt)**

IoC signifie Inversion of Control, ou inversion de contrôle. Ce n'est plus le développeur qui crée et gère les objets, mais le **conteneur Spring**. Il crée les objets (beans), gère leur cycle de vie et injecte leurs dépendances. Cela réduit le couplage et facilite les tests.

**4. Injection de dépendances et conditions nécessaires (2 pts)**

**Définition.** Une dépendance est un objet dont une classe a besoin pour fonctionner. L'injection consiste à fournir cet objet dynamiquement, au lieu de le créer avec `new` dans la classe. C'est la manière dont Spring applique l'IoC.

**Conditions :**

1. La classe à injecter est déclarée comme bean : `@Component`, `@Service`, `@Repository` ou `@Bean`.
2. La classe qui reçoit l'objet est aussi un bean géré par Spring.
3. L'emplacement de l'injection est indiqué par `@Autowired` (constructeur, setter ou attribut).
4. Le bean correspond au type demandé, idéalement une interface qu'il implémente.
5. Les beans se trouvent dans un package scanné : celui de la classe principale, un sous-package, ou un package indiqué par `@ComponentScan`.

## Exercice 3 : Étude de cas « gestion-stock » (8 points)

Le sujet annonce 8 points, mais le barème détaillé donne 7,5.

**1. Description Maven du projet (0,5 pt)**

```xml
<groupId>soft.dev</groupId>
<artifactId>gestion-stock</artifactId>
<version>1.0.0</version>
<packaging>jar</packaging>
```

**2. Trois dépendances nécessaires (1,5 pt)**

- `spring-boot-starter-web` : Spring MVC et serveur Tomcat embarqué.
- `spring-boot-starter-data-jpa` : persistance avec JPA et Hibernate.
- `spring-boot-starter-thymeleaf` : moteur de templates pour les vues.

On peut aussi citer `mysql-connector-j`, le pilote de la base de données.

**3. Différence entre dépendance et plugin (1 pt)**

- Une **dépendance** est une bibliothèque externe dont le code du projet a besoin (compilation, test ou exécution). Exemple : JUnit.
- Un **plugin** étend Maven lui-même : il ajoute des tâches au processus de construction. Exemple : `tomcat7-maven-plugin`, qui permet la commande `mvn tomcat7:run`.

**4. Méthode requête de Spring Data (0,5 pt)**

C'est une méthode déclarée dans un repository, dont Spring Data génère la requête automatiquement **à partir de son nom**, sans écrire de SQL.

```java
List<Produit> findByDesignation(String designation);
```

**5. Fonctionnement du modèle MVC pour l'insertion d'un objet (1 pt)**

1. Le navigateur demande le formulaire (GET `/categorie/form`).
2. Le **contrôleur** place un objet vide dans le `Model` et retourne le nom de la **vue**.
3. Thymeleaf génère le formulaire HTML, que l'utilisateur remplit puis envoie (POST `/categorie/save`).
4. Spring remplit l'objet du **modèle** avec les valeurs saisies et le passe à la méthode du contrôleur.
5. Le contrôleur appelle `save` du repository, qui insère l'objet dans la base.
6. Le contrôleur retourne une vue de confirmation ou redirige vers la liste.

**6. Contrôleur pour l'insertion d'une nouvelle catégorie (2 pts)**

```java
package web;

@Controller
@RequestMapping("/categorie")
public class CategorieController {

    @Autowired
    private CategorieRepository categorieRepos;

    // 1. Afficher le formulaire de saisie
    @RequestMapping(value = "/form", method = RequestMethod.GET)
    public String formCategorie(Model model) {
        model.addAttribute("categorie", new Categorie());
        return "formCategorie";
    }

    // 2. Enregistrer la catégorie saisie
    @RequestMapping(value = "/save", method = RequestMethod.POST)
    public String save(Categorie categorie) {
        categorieRepos.save(categorie);
        return "confirmation";
    }
}
```

**7. Étapes pour automatiser la validation avec Thymeleaf (1 pt)**

1. **Ajouter la dépendance** `spring-boot-starter-validation` dans `pom.xml`.
2. **Annoter les attributs** de l'entité `Categorie` avec les contraintes.
3. **Modifier la méthode `save`** : `@Valid` devant l'objet, suivi immédiatement d'un paramètre `BindingResult`.
4. **Tester les erreurs** avec `hasErrors()` : s'il y en a, retourner le formulaire sans enregistrer.
5. **Afficher les erreurs** dans la vue avec `th:errors`, à côté de chaque champ.

Dans l'entité :

```java
@NotNull
@Size(min = 3, max = 50)
private String code;
```

Dans le contrôleur :

```java
@RequestMapping(value = "/save", method = RequestMethod.POST)
public String save(@Valid Categorie categorie, BindingResult bindingResult) {
    if (bindingResult.hasErrors())
        return "formCategorie";
    categorieRepos.save(categorie);
    return "confirmation";
}
```

Dans la vue `formCategorie.html` :

```html
<form th:action="@{/categorie/save}" method="post" th:object="${categorie}">
  <input type="text" th:field="*{code}"/>
  <span th:errors="*{code}"></span>
  <input type="text" th:field="*{description}"/>
  <button type="submit">Enregistrer</button>
</form>
```

## Ce qui change par rapport au sujet « Jour »

| Nouveau dans « Soir » | Identique ou presque |
|---|---|
| Intérêts de la séparation des responsabilités | IoC et injection de dépendances |
| Persistance, SSR | Description Maven et trois dépendances |
| Présentation de Spring Boot | Dépendance et plugin |
| DAO, ORM, @Query, @ComponentScan, @Service, @Transient | Hibernate, EntityManager |
| Étapes MVC d'une insertion, validation | Méthode requête, contrôleur d'insertion |
