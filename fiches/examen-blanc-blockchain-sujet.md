# Examen blanc : Blockchain

Sujet d'entraînement, non officiel, préparé à partir du cours. Durée : 2 h. Sans documents ni PC. Total : 20 points. Réponds sur une feuille.

## Exercice 1 : Fondamentaux (5 points)

**1.** Définir la blockchain et expliquer ses trois propriétés. (1,5 pt)

**2.** Un pirate modifie une transaction dans le bloc n° 50 d'une blockchain qui en compte 200. Expliquer, étape par étape, pourquoi sa fraude échoue. (1,5 pt)

**3.** Pour chaque situation, choisir un type de blockchain (publique, privée, consortium, hybride) et justifier en une phrase. (2 pts)

- a) Une monnaie que tout le monde peut utiliser et valider.
- b) Huit compagnies d'assurance concurrentes partagent un registre des sinistres.
- c) Une usine enregistre ses contrôles qualité internes, avec ses seuls serveurs.
- d) Une entreprise garde ses données en interne, mais publie chaque jour un hash sur Ethereum.

## Exercice 2 : Mécanismes (5 points)

**1.** Comparer la preuve de travail et la preuve d'enjeu : principe, avantage, inconvénient. (1,5 pt)

**2.** Alice envoie une transaction signée à Bob. (1 pt)

- a) Avec quelle clé Alice signe-t-elle ? Avec quelle clé vérifie-t-on ?
- b) Citer deux garanties apportées par la signature.

**3.** Une transaction Ethereum consomme 50 000 unités de gaz, au prix de 30 Gwei l'unité. (1 pt)

- a) Calculer son coût en Gwei, puis en Ether.
- b) Pourquoi Ethereum utilise-t-il le gaz ?

**4.** Quelle est la différence entre le modèle UTXO et le modèle de comptes ? (0,5 pt)

**5.** Donner le rôle de chaque élément d'Hyperledger Fabric : chaincode, canal, MSP, ordering. (1 pt)

## Exercice 3 : Lecture de code (4 points)

**1.** On reprend le contrat Coin du cours, avec `require`. A a déployé le contrat. Les appels suivants sont exécutés dans l'ordre. (1,5 pt)

| N° | Appelant | Appel |
|---|---|---|
| 1 | A | `mint(A, 1000)` |
| 2 | A | `send(B, 300)` |
| 3 | B | `mint(B, 500)` |
| 4 | B | `send(C, 100)` |
| 5 | C | `send(A, 150)` |

Indiquer les appels refusés et pourquoi, puis donner les soldes finaux de A, B et C.

**2.** Le contrat suivant contient **trois erreurs**. Les trouver et expliquer la conséquence de chacune. (1,5 pt)

```text
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract Cagnotte {
    address public owner;
    mapping(address => uint) public dons;

    constructor() {
        owner = msg.sender;
    }

    function donner() public {
        dons[msg.sender] += msg.value;
    }

    function rembourser() public {
        uint montant = dons[msg.sender];
        (bool ok, ) = msg.sender.call{value: montant}("");
        require(ok, "Echec");
        dons[msg.sender] = 0;
    }

    // Reservee au proprietaire
    function vider() public {
        payable(msg.sender).transfer(address(this).balance);
    }
}
```

**3.** Réécrire correctement la fonction `rembourser`. (1 pt)

## Exercice 4 : Étude de cas, certification des diplômes (6 points)

Plusieurs universités veulent lutter contre les faux diplômes. Chaque université autorisée enregistre ses diplômes sur une blockchain commune. Un recruteur doit pouvoir vérifier l'authenticité d'un diplôme reçu en PDF.

**1.** Quel type de blockchain et quel consensus proposez-vous ? Justifier. (1 pt)

**2.** Faut-il stocker le PDF du diplôme sur la blockchain ? Que stocker on-chain et off-chain ? (1 pt)

**3.** Écrire en Solidity le contrat `RegistreDiplomes` : (3,5 pts)

- l'**admin** est celui qui déploie le contrat ;
- `autoriser(address universite)` : réservée à l'admin ;
- `enregistrer(bytes32 empreinte)` : réservée aux universités autorisées, et un diplôme ne peut pas être enregistré deux fois ;
- `verifier(bytes32 empreinte)` : retourne vrai si le diplôme existe, sans modifier l'état ;
- un **événement** est émis à chaque enregistrement ;
- utiliser au moins un `modifier`.

**4.** Un candidat change sa mention dans le PDF. Expliquer comment le recruteur détecte la fraude. (0,5 pt)
