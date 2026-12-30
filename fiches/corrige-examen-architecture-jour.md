# Corrigé : examen Architecture logicielle, sujet « Jour »

Sujet du 05/01/2026, 3e année GLID, 2 h, documents et PC autorisés, sans Internet. Corrigé proposé à partir du cours : ce n'est pas le corrigé officiel de l'enseignant.

## Exercice 1 : Généralités (4 points)

**1. Citer trois avantages de l'utilisation d'une architecture logicielle (1,5 pt)**

- **Maintenance simplifiée** : les couches sont séparées, donc une modification reste localisée.
- **Réutilisabilité** : un module peut être repris dans une autre application.
- **Testabilité** : chaque partie peut être testée séparément.

Autres réponses possibles : clarté et organisation, évolutivité, interopérabilité.

**2. Différence entre logique métier et logique de présentation (1 pt)**

La **logique métier** est le cœur fonctionnel de l'application : elle gère les données et les règles du domaine (le QUOI). Elle est indépendante de l'interface. Exemple : calculer le prix total d'un stock.

La **logique de présentation** définit comment l'interface affiche les données et réagit aux actions de l'utilisateur (le COMMENT). Exemple : afficher ce total dans une page web.

La présentation s'appuie sur le métier, jamais l'inverse.

**3. Une architecture MVC est-elle obligatoirement 3-tiers ? (1,5 pt)**

**Non.** Ce sont deux découpages différents :

- **MVC** organise surtout la partie présentation en trois rôles : modèle, vue, contrôleur.
- Le **3-tiers** découpe toute l'application en trois niveaux : présentation, métier, accès aux données.

Une application MVC peut fonctionner sur un seul niveau, par exemple une application Swing sans base de données. Les deux peuvent aussi se combiner : dans Spring Boot, MVC structure la couche web d'une application multicouche.

## Exercice 2 : Spring Boot (8 points)

**1. Architecture logicielle adoptée par Spring Boot (1 pt)**

Une architecture **multicouche** : Controller (présentation) → Service (métier) → Repository (accès aux données) → base de données. La couche web suit le modèle **MVC**.

**2. Description des éléments de persistance (4 pts, soit 0,5 par élément)**

| N° | Élément | Description |
|---|---|---|
| 1 | Repository | Composant de la couche d'accès aux données. Avec Spring Data, une interface dont Spring génère l'implémentation |
| 2 | JPA | Java Persistence API : spécification qui définit la correspondance entre objets Java et base de données, sans implémentation |
| 3 | Hibernate | Framework ORM qui implémente JPA, utilisé par défaut par Spring Boot |
| 4 | JDBC | API Java standard de bas niveau pour communiquer avec une base relationnelle en SQL, via un driver |
| 5 | JpaRepository | Interface de Spring Data JPA à étendre, qui fournit les opérations CRUD, la pagination et le tri |
| 6 | @Entity | Annotation qui déclare une classe persistante, associée à une table |
| 7 | EntityManager | Interface JPA qui manipule les entités : persist, find, merge, remove, createQuery |
| 8 | FetchType.EAGER | Mode de chargement où la collection liée est récupérée en même temps que l'entité, contrairement à LAZY |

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

**1. Description Maven du projet (1 pt)**

```xml
<groupId>soft.dev</groupId>
<artifactId>gestion-stock</artifactId>
<version>1.0.0</version>
<packaging>jar</packaging>
```

Le groupId identifie l'entreprise et le groupe, l'artifactId le nom du projet.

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

Cette méthode retourne les produits qui ont la désignation donnée.

**5. Rôle de Thymeleaf dans l'architecture MVC (0,5 pt)**

Thymeleaf est le moteur de templates : il joue le rôle de la **vue**. Il génère côté serveur la page HTML à partir des données que le contrôleur a placées dans le `Model`.

**6. Contrôleur pour l'insertion d'une nouvelle catégorie (2,5 pts)**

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
        return "redirect:/categorie/index";
    }

    // 3. Afficher la liste des catégories (utile pour la question 7)
    @RequestMapping(value = "/index", method = RequestMethod.GET)
    public String index(Model model) {
        model.addAttribute("categories", categorieRepos.findAll());
        return "categories";
    }
}
```

À ne pas oublier : `@Controller`, `@Autowired`, **deux** méthodes pour l'insertion (GET pour le formulaire, POST pour l'enregistrement), l'objet vide dans le `Model`, et l'appel à `save`. La méthode `index` est un complément.

**7. Template Thymeleaf affichant la liste des catégories (1 pt)**

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
  <meta charset="utf-8"/>
  <title>Liste des catégories</title>
</head>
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

Le nom `categories` doit être exactement celui utilisé dans `model.addAttribute`.

## Gestion du temps conseillée (2 h)

| Partie | Temps |
|---|---|
| Lecture du sujet | 5 min |
| Exercice 1 | 20 min |
| Exercice 2 | 40 min |
| Exercice 3 | 45 min |
| Relecture | 10 min |
