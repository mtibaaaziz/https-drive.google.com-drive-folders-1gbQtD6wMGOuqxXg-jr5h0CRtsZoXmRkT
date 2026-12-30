# Corrigé : examen blanc Blockchain

Sujet d'entraînement, non officiel. Le barème détaillé sert à te noter toi-même.

## Exercice 1 : Fondamentaux (5 points)

**1. Définition et propriétés (1,5 pt : 0,75 + 3 × 0,25)**

La blockchain est une technologie de stockage et de transmission d'informations, sans organe central de contrôle. C'est une chaîne de blocs liés par leurs hashs et répliquée sur un réseau pair-à-pair.

- **Transparence** : chacun peut consulter les échanges depuis la création.
- **Sécurité** : le hachage rend la modification quasiment impossible.
- **Décentralisation** : aucune autorité centrale ne contrôle le réseau.

**2. Pourquoi la fraude échoue (1,5 pt : 0,5 par idée)**

1. Modifier la transaction change le hash du bloc 50.
2. Le bloc 51 contient l'ancien hash : la chaîne est rompue. Il faut recalculer les blocs 50 à 200, ce qui demande un travail énorme en PoW.
3. Les autres nœuds ont la bonne copie et rejettent la sienne. Il faudrait contrôler la majorité du réseau (51 %).

**3. Types de blockchain (2 pts : 0,5 par situation)**

| Situation | Type | Justification |
|---|---|---|
| a | Publique | Ouverte à tous, sans autorisation |
| b | Consortium | Plusieurs organisations se partagent la validation et la gouvernance |
| c | Privée | Une seule organisation contrôle le réseau |
| d | Hybride | Données privées, ancrage régulier dans une blockchain publique |

Pour c, tu peux ajouter qu'avec un seul acteur, l'intérêt d'une blockchain est limité. C'est une bonne remarque critique.

## Exercice 2 : Mécanismes (5 points)

**1. PoW et PoS (1,5 pt : 0,5 par ligne)**

| | PoW | PoS |
|---|---|---|
| Principe | Résoudre un puzzle cryptographique (trouver un nonce) | Validateur choisi selon la mise déposée |
| Avantage | Sécurité éprouvée | Très faible consommation d'énergie |
| Inconvénient | Énorme consommation, matériel coûteux | Avantage aux gros détenteurs |

**2. Signature (1 pt : 0,5 + 0,5)**

- a) Alice signe avec sa **clé privée**. On vérifie avec la **clé publique d'Alice**.
- b) Deux garanties parmi : authentification ou autorisation, intégrité, non-répudiation.

Piège : la clé de Bob n'intervient pas. Elle servirait à chiffrer un message secret pour lui.

**3. Gaz (1 pt : 0,5 + 0,5)**

- a) 50 000 × 30 = **1 500 000 Gwei**. Comme 1 Ether = 10^9 Gwei, le coût est de **0,0015 Ether**.
- b) Le gaz mesure et fait payer le calcul. Il rémunère le réseau et empêche les boucles infinies et les abus.

**4. UTXO ou comptes (0,5 pt)**

UTXO (Bitcoin) : une transaction consomme des sorties non dépensées et en crée de nouvelles. Comptes (Ethereum) : chaque compte a un solde, mis à jour directement.

**5. Hyperledger Fabric (1 pt : 0,25 par élément)**

- **Chaincode** : le smart contract de Fabric, qui contient la logique métier.
- **Canal** : sous-réseau privé entre certains membres.
- **MSP** : gère les identités et l'authentification (certificats X.509).
- **Ordering** : ordonne les transactions et les regroupe en blocs.

## Exercice 3 : Lecture de code (4 points)

**1. Exécution du contrat Coin (1,5 pt : 0,75 pour les refus, 0,75 pour les soldes)**

| N° | Résultat | A | B | C |
|---|---|---|---|---|
| 1 | Accepté | 1000 | 0 | 0 |
| 2 | Accepté | 700 | 300 | 0 |
| 3 | **Refusé** : B n'est pas le minter | 700 | 300 | 0 |
| 4 | Accepté | 700 | 200 | 100 |
| 5 | **Refusé** : C a 100, moins que 150 | 700 | 200 | 100 |

Soldes finaux : **A = 700, B = 200, C = 100**. Vérification : le total fait bien 1000.

**2. Les trois erreurs (1,5 pt : 0,5 par erreur expliquée)**

1. **`donner` n'est pas `payable`** : elle ne peut pas recevoir d'Ether. Le contrat ne compile même pas, à cause de `msg.value`.
2. **`rembourser` envoie les fonds avant de remettre le solde à zéro** : un contrat malveillant peut rappeler la fonction pendant l'envoi et se faire rembourser plusieurs fois. C'est la **réentrance**, comme pour The DAO.
3. **`vider` ne contrôle pas l'appelant** : n'importe qui peut prendre tout l'argent. Le commentaire ne protège rien.

**3. Fonction corrigée (1 pt)**

```text
function rembourser() public {
    uint montant = dons[msg.sender];
    require(montant > 0, "Aucun don");               // 1. verifier
    dons[msg.sender] = 0;                            // 2. mettre a jour
    (bool ok, ) = msg.sender.call{value: montant}(""); // 3. envoyer
    require(ok, "Echec");
}
```

L'essentiel est l'ordre **checks-effects-interactions**. Compte 0,75 pt si seul `require(montant > 0)` manque.

Contrat complet corrigé, pour information :

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract Cagnotte {
    address public owner;
    mapping(address => uint) public dons;

    modifier onlyOwner() {
        require(msg.sender == owner, "Non autorise");
        _;
    }

    constructor() {
        owner = msg.sender;
    }

    function donner() public payable {
        dons[msg.sender] += msg.value;
    }

    function rembourser() public {
        uint montant = dons[msg.sender];
        require(montant > 0, "Aucun don");
        dons[msg.sender] = 0;
        (bool ok, ) = msg.sender.call{value: montant}("");
        require(ok, "Echec");
    }

    function vider() public onlyOwner {
        payable(msg.sender).transfer(address(this).balance);
    }
}
```

## Exercice 4 : Certification des diplômes (6 points)

**1. Type et consensus (1 pt : 0,5 + 0,5)**

- **Consortium** : plusieurs universités connues partagent la gouvernance.
- **PoA ou PBFT** : les validateurs sont peu nombreux et identifiés, donc pas besoin de minage. C'est rapide et économe.

Les recruteurs doivent avoir un accès en lecture. Une blockchain publique est acceptable si elle est bien justifiée.

**2. On-chain et off-chain (1 pt : 0,25 + 0,75)**

**Non**, le PDF ne va pas sur la blockchain : stockage coûteux, et données personnelles impossibles à effacer.

- **On-chain** : le hash du diplôme, l'université émettrice, la date.
- **Off-chain** : le PDF, chez l'université, l'étudiant ou sur un stockage chiffré.

**3. Contrat RegistreDiplomes (3,5 pts)**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract RegistreDiplomes {
    struct Diplome {
        address universite;
        uint date;
    }

    address public admin;
    mapping(address => bool) public autorisees;
    mapping(bytes32 => Diplome) public diplomes;

    event DiplomeEnregistre(bytes32 indexed empreinte, address indexed universite);

    modifier onlyAdmin() {
        require(msg.sender == admin, "Reserve a l'admin");
        _;
    }

    modifier onlyUniversite() {
        require(autorisees[msg.sender], "Universite non autorisee");
        _;
    }

    constructor() {
        admin = msg.sender;
    }

    function autoriser(address universite) public onlyAdmin {
        autorisees[universite] = true;
    }

    function enregistrer(bytes32 empreinte) public onlyUniversite {
        require(diplomes[empreinte].universite == address(0), "Deja enregistre");
        diplomes[empreinte] = Diplome(msg.sender, block.timestamp);
        emit DiplomeEnregistre(empreinte, msg.sender);
    }

    function verifier(bytes32 empreinte) public view returns (bool) {
        return diplomes[empreinte].universite != address(0);
    }
}
```

| Élément attendu | Points |
|---|---|
| Structure : pragma, `contract`, variables d'état | 0,5 |
| `constructor` avec `admin = msg.sender` | 0,5 |
| `mapping` pour les universités et les diplômes | 0,5 |
| `modifier` avec `require` et `_;` | 0,5 |
| `autoriser` et `enregistrer` protégées, sans doublon | 0,75 |
| Événement déclaré et émis | 0,25 |
| `verifier` en `view` avec le bon retour | 0,5 |

Un simple `mapping(bytes32 => bool)` à la place du `struct` est aussi une bonne réponse.

**4. Détection de la fraude (0,5 pt)**

Le recruteur calcule le hash du PDF reçu et appelle `verifier`. Le fichier modifié a un hash totalement différent, absent du registre : la fonction retourne `false`.

## Interpréter ta note

| Note | Que faire |
|---|---|
| 16 et plus | Relis seulement tes erreurs |
| 11 à 15 | Revois les sections de la fiche liées à tes erreurs |
| 10 et moins | Reprends la fiche, puis refais les exercices 3 et 4 |

Erreur en exercice 1 : fiche sections 1 et 2. Exercice 2 : sections 3 à 6. Exercices 3 et 4 : sections 7 à 9.
