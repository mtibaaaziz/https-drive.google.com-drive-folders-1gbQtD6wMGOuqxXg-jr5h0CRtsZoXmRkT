# Fiche : Blockchain

Examen : lundi 04/01, 11h00-13h00, salle 1.4. Fiche tirée du support de 200 diapos et des TP. Il n'y a pas d'ancien sujet dans le Drive : ⭐ marque ce que **je** juge le plus probable, d'après la place donnée dans le cours.

## 1. Les fondamentaux

⭐ **Définition.** Technologie de stockage et de transmission d'informations, **sans organe central de contrôle**. C'est une chaîne de blocs liés entre eux par leurs hashs, répliquée sur un réseau pair-à-pair. On parle aussi de registre distribué (DLT).

⭐ **Trois propriétés**
- **Transparence** : chacun peut consulter les échanges depuis la création.
- **Sécurité** : le hachage rend la modification quasiment impossible.
- **Décentralisation** : pas d'autorité centrale.

**L'île de Yap (exemple du cours).** Un banquier qui tient seul le registre est un point de défaillance unique. Si tout le village a une copie du registre et que des validateurs vérifient, on n'a plus besoin du banquier.

⭐ **Pourquoi est-elle inviolable ?**
1. Chaque bloc contient le hash du bloc précédent.
2. Modifier un bloc change son hash, donc rompt le lien avec le suivant.
3. Il faut recalculer ce bloc et tous les suivants.
4. Il faut aussi l'imposer à la majorité du réseau (attaque des 51 %).

**Quand l'utiliser ?** Quand plusieurs acteurs manquent de confiance entre eux et veulent se passer d'un tiers. Avec un seul acteur, elle n'a guère de sens.

**Dates.** 2008 : article de Satoshi Nakamoto. 2009 : Bitcoin. 2013 : livre blanc d'Ethereum (Vitalik Buterin). 2015 : lancement d'Ethereum et d'Hyperledger. 2016 : hack de The DAO.

## 2. Les types de blockchain

⭐ **Les quatre types**

| Type | Accès et validation | Exemple |
|---|---|---|
| **Publique** | Ouverte à tous, tout le monde peut valider | Bitcoin, Ethereum |
| **Privée** | Contrôlée, validateurs connus et peu nombreux | Réseau interne d'entreprise |
| **Consortium** | Plusieurs organisations se partagent la gouvernance | R3 Corda, Hyperledger Fabric |
| **Hybride** | Privée, avec ancrage régulier d'un hash dans une publique | Solutions mixtes |

## 3. Cryptographie

⭐ **Fonction de hachage.** Transforme une donnée de taille quelconque en empreinte de taille fixe, souvent 256 bits (SHA-256, Keccak-256).
- Rapide à calculer.
- Irréversible : on ne retrouve pas la donnée.
- Collisions extrêmement improbables.
- Un seul bit modifié change totalement le hash : cela garantit l'**intégrité**.

⭐ **Symétrique ou asymétrique ?**

| Symétrique | Asymétrique |
|---|---|
| Une seule clé pour chiffrer et déchiffrer | Une paire : clé publique et clé privée |
| Problème : partager la clé | La clé privée n'est jamais transmise |
| Ex. : César | Ex. : RSA, courbes elliptiques (ECC) |

Bitcoin et Ethereum utilisent **ECC** : une clé de 256 bits vaut une clé RSA de 3072 bits.

⭐ **Signer une transaction**
1. L'émetteur calcule le hash de la transaction.
2. Il le signe avec sa **clé privée**.
3. Le réseau vérifie avec la **clé publique** et compare les hashs.

Garanties : autorisation, intégrité, non-répudiation.

**À retenir.** Clé privée de l'émetteur : authentifier. Clé publique du destinataire : garder secret.

**Adresse Ethereum.** Clé privée (256 bits) → clé publique → adresse (hash, 160 bits, soit 20 octets).

**Arbre de Merkle.** Les données sont aux feuilles et les hashs se combinent par paires jusqu'à la racine. Avantage : après un changement, on recalcule seulement le chemin concerné.

## 4. Blocs, minage et consensus

⭐ **Création d'un bloc**
1. **Validation** : un nœud vérifie la transaction.
2. **Diffusion** sur le réseau, en attente.
3. **Construction** : un mineur choisit des transactions.
4. **Preuve de travail** : il cherche un hash valide.
5. **Proposition** : les autres nœuds vérifient et ajoutent le bloc.

Bitcoin : un bloc toutes les 10 minutes environ, avec une difficulté ajustée.

⭐ **Preuve de travail (PoW)**

```text
H = hash(en-tête du bloc, nonce)
si H < seuil de difficulté : bloc trouvé
sinon : changer le nonce et recommencer
```

Difficile à trouver, facile à vérifier.

**Rôle du consensus.** Tous les nœuds ont les mêmes informations, seuls les blocs valides sont ajoutés, et aucune entité ne contrôle seule le réseau.

⭐ **Les algorithmes**

| Algorithme | Principe | Usage |
|---|---|---|
| **PoW** | Résoudre un puzzle cryptographique | Bitcoin |
| **PoS** | Validateur choisi selon sa mise | Ethereum aujourd'hui |
| **PoA** | Petit nombre de nœuds de confiance | Blockchains privées |
| **DPoS** | Délégués élus par la communauté | EOS.IO |
| **PoET** | Attente aléatoire, le premier fini forge | Sawtooth |
| **PBFT** | Vote des nœuds, majorité des 2/3 | Hyperledger (selon le cours) |
| **ABFT** | Gossip et vote virtuel | Hashgraph |

⭐ **PoW ou PoS ?** PoW : sécurité éprouvée, mais énorme consommation d'énergie et matériel coûteux. PoS : très économe, mais avantage aux gros détenteurs.

**Deux blocs en même temps ?** Deux chaînes coexistent un moment, puis la plus longue l'emporte.

⭐ **Forks**

| Soft fork | Hard fork |
|---|---|
| Changement mineur | Changement majeur |
| Rétrocompatible | Non rétrocompatible, la chaîne peut se séparer |
| Ex. : SegWit | Ex. : Ethereum et Ethereum Classic, 2016 |

## 5. Bitcoin et Ethereum

⭐ **Comparaison**

| | Bitcoin | Ethereum |
|---|---|---|
| But | Monnaie électronique | Plateforme de smart contracts |
| Modèle | UTXO | Comptes avec solde |
| Programmation | Script limité | Solidity, Turing-complet |
| Consensus | PoW | PoW à l'origine, puis PoS |
| Hachage | SHA-256 | Keccak-256 |

**UTXO.** Sortie de transaction non dépensée. Une transaction consomme des UTXO et en crée de nouvelles.

⭐ **Deux types de comptes Ethereum**
- **EOA** (compte externe) : contrôlé par une clé privée, il initie les transactions.
- **CA** (compte de contrat) : contrôlé par du code, il s'exécute quand on l'appelle.

⭐ **Le gaz.** Unité qui mesure le calcul nécessaire à une opération. Il rémunère le réseau et empêche les boucles infinies.
- Coût = gaz utilisé × prix du gaz.
- Transfert simple : 21 000 unités de gaz.
- 1 Ether = 10^18 Wei.

*Exemple* : 21 000 × 20 Gwei = 420 000 Gwei = 0,00042 Ether (1 Gwei = 10^9 Wei).

**EVM.** Machine virtuelle qui exécute le bytecode des contrats sur chaque nœud.

**Nonce.** Dans le minage : nombre à faire varier. Dans un compte Ethereum : compteur de transactions, contre la double dépense et le rejeu.

**The DAO (2016).** Une faille permet de siphonner environ 50 M$. La communauté vote un hard fork, d'où deux chaînes : Ethereum et Ethereum Classic.

## 6. Hyperledger Fabric

**Pourquoi une blockchain permissionnée ?** Santé, banque, industrie : il faut de la confidentialité et un accès restreint.

⭐ **Composants de Fabric**

| Composant | Rôle |
|---|---|
| **Peers** | Nœuds : endossement et engagement des transactions |
| **Ordering** | Ordonne les transactions en blocs |
| **Chaincode** | Le smart contract de Fabric |
| **Ledger** | Registre des transactions et de l'état |
| **Canaux** | Sous-réseaux privés entre certains membres |
| **MSP** | Gestion des identités (certificats X.509) |

Particularités : pas de cryptomonnaie, consensus enfichable, architecture modulaire. Projet de la Linux Foundation, 2015.

**Autres projets.** Indy (identité), Sawtooth (PoET), Besu (client Ethereum), Burrow.

## 7. DApps, défis et solutions

**DApp.** Application décentralisée dont la logique repose sur des smart contracts.
- **Augur** : marchés de prédiction. Rôles : créateur, trader, reporter. Jeton de réputation : REP.
- **Grid+** : vente d'énergie. Agent intelligent, jeton BOLT (ERC20), paiements off-chain.

⭐ **Défis et solutions**

| Défi | Solutions |
|---|---|
| Consensus coûteux en énergie | PoS, PBFT, Hashgraph |
| Faible débit | On-chain : taille des blocs, SegWit. Off-chain : Lightning (Bitcoin), Raiden (Ethereum) |
| Confidentialité | Permissions, chiffrement, engagement par hash |
| Paiement conditionnel | Escrow, multisig |
| Stockage | IPFS pour les fichiers, hash on-chain |

- **Escrow** : fonds bloqués jusqu'à ce que les conditions soient remplies.
- **Multisig** : m signatures requises parmi n clés.
- **IPFS** : retrouve un fichier par le **hash de son contenu**, pas par son emplacement.

⭐ **On-chain ou off-chain ?** On-chain : le minimum utile au contrat. Off-chain : documents et médias, avec seulement leur hash on-chain.

## 8. Smart contracts

⭐ **Définition.** Programme stocké sur la blockchain, qui exécute automatiquement des conditions prédéfinies, sans tiers de confiance. Une fois déployé, son code est **immuable**. *Exemple* : une serrure connectée s'ouvre quand le loyer est payé.

⭐ **Du code au déploiement.** Solidity → compilation → **bytecode** (exécuté par l'EVM) et **ABI** (description des fonctions pour les applications) → déploiement → adresse du contrat.

**Outils**

| Outil | Rôle |
|---|---|
| Remix | IDE web |
| Hardhat | Compiler, tester, déployer |
| MetaMask | Portefeuille dans le navigateur |
| ethers.js | Relier une application web au contrat |

```bash
npm install --save-dev hardhat
npx hardhat init
npx hardhat node
npx hardhat test
npx hardhat ignition deploy ./ignition/modules/Mod.js --network localhost
```

## 9. Solidity

**Types**

| Type | Contenu |
|---|---|
| `uint`, `int` | Entier 256 bits, non signé ou signé |
| `bool`, `string` | Booléen, texte |
| `address` | Adresse de 20 octets |
| `mapping(address => uint)` | Table clé-valeur |
| `struct`, `enum` | Type composé, liste d'états |

⭐ **Visibilité et mots-clés**

| Mot | Sens |
|---|---|
| `public` | Appelable partout ; crée un getter pour une variable |
| `external` | Appelable de l'extérieur |
| `internal` | Contrat et contrats dérivés |
| `private` | Ce contrat seulement |
| `view` | Lit l'état sans le modifier |
| `pure` | Ne lit ni ne modifie l'état |
| `payable` | Peut recevoir de l'Ether |

`private` ne rend pas une donnée secrète : tout reste visible sur la blockchain.

⭐ `msg.sender` : adresse de l'appelant. `msg.value` : montant envoyé, en Wei.

⭐ **Gestion des erreurs.** Les trois annulent la transaction.

| | Quand l'utiliser |
|---|---|
| `require` | Vérifier une entrée ou un droit, **avant** d'agir |
| `assert` | Vérifier ce qui doit toujours être vrai ; un échec signale un bug |
| `revert` | Annuler explicitement |

**`if ... return` ou `require` ?** Avec `if ... return`, la transaction est enregistrée même si rien n'est fait. Avec `require`, elle est annulée et le gaz restant est rendu.

⭐ **Contrat 1 : stockage simple**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract SimpleStorage {
    uint private x;

    constructor(uint _x) {
        x = _x;
    }

    function set(uint _x) public {
        x = _x;
    }

    function get() public view returns (uint) {
        return x;
    }
}
```

⭐ **Contrat 2 : Coin (monnaie)**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract Coin {
    address public minter;
    mapping(address => uint) public balances;

    event Sent(address from, address to, uint amount);

    constructor() {
        minter = msg.sender;
    }

    // Seul le créateur peut frapper de la monnaie
    function mint(address receiver, uint amount) public {
        require(msg.sender == minter, "Reserve au minter");
        balances[receiver] += amount;
    }

    function send(address receiver, uint amount) public {
        require(balances[msg.sender] >= amount, "Solde insuffisant");
        balances[msg.sender] -= amount;
        balances[receiver] += amount;
        emit Sent(msg.sender, receiver, amount);
    }
}
```

*Trace* : mint(minter, 2000), puis send(B, 600) → minter 1400, B 600.

⭐ **Contrat 3 : Ballot (vote), avec modificateurs**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract Ballot {
    struct Voter { uint weight; bool voted; uint vote; }
    enum Stage { Init, Reg, Vote, Done }

    address public chairperson;
    Stage public stage;
    uint public startTime;
    mapping(address => Voter) public voters;
    uint[] public voteCounts;

    event VotingCompleted();

    modifier onlyBy(address a) {
        require(msg.sender == a, "Non autorise");
        _;
    }

    modifier validStage(Stage s) {
        require(stage == s, "Mauvaise etape");
        _;
    }

    constructor(uint numProposals) {
        chairperson = msg.sender;
        voters[chairperson].weight = 2;
        voteCounts = new uint[](numProposals);
        stage = Stage.Reg;
        startTime = block.timestamp;
    }

    function register(address voter)
        public onlyBy(chairperson) validStage(Stage.Reg)
    {
        require(voters[voter].weight == 0, "Deja inscrit");
        voters[voter].weight = 1;
        if (block.timestamp >= startTime + 10 days) {
            stage = Stage.Vote;
            startTime = block.timestamp;
        }
    }

    function vote(uint p) public validStage(Stage.Vote) {
        Voter storage v = voters[msg.sender];
        require(v.weight > 0, "Non inscrit");
        require(!v.voted, "Deja vote");
        require(p < voteCounts.length, "Proposition invalide");
        v.voted = true;
        v.vote = p;
        voteCounts[p] += v.weight;
        if (block.timestamp >= startTime + 1 days) {
            stage = Stage.Done;
            emit VotingCompleted();
        }
    }

    function winningProposal()
        public view validStage(Stage.Done) returns (uint winner)
    {
        uint max = 0;
        for (uint i = 0; i < voteCounts.length; i++) {
            if (voteCounts[i] > max) {
                max = voteCounts[i];
                winner = i;
            }
        }
        assert(max > 0);
    }
}
```

**À comprendre**
- `modifier` : gardien exécuté avant la fonction. `_;` désigne la place du corps de la fonction.
- `enum` : représente les étapes du vote, codées 0, 1, 2, 3.
- `event` : prévient les applications clientes, avec 3 paramètres indexés au maximum.
- `assert(max > 0)` : évite de déclarer la proposition 0 gagnante sans aucun vote.
- Le président a un poids de 2, les électeurs un poids de 1.

⭐ **Sécurité : checks-effects-interactions.** 1) vérifier les conditions, 2) mettre à jour l'état, 3) envoyer les fonds. Le hack de The DAO vient d'un envoi fait avant la mise à jour du solde (réentrance).

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract Banque {
    mapping(address => uint) public soldes;

    function deposer() public payable {
        soldes[msg.sender] += msg.value;
    }

    function retirer(uint montant) public {
        require(soldes[msg.sender] >= montant, "Solde insuffisant");
        soldes[msg.sender] -= montant;
        (bool ok, ) = msg.sender.call{value: montant}("");
        require(ok, "Echec du transfert");
    }
}
```

## 10. Points où le cours est ancien ou approximatif

À l'examen, reste proche de la version de ton enseignant. Voici ce qui diffère :

| Dans le cours | Aujourd'hui |
|---|---|
| `function Coin() public` comme constructeur | `constructor()` depuis Solidity 0.5 |
| `now`, `constant`, événement sans `emit` | `block.timestamp`, `view`, `emit` |
| Visibilité par défaut `private` | Pour une variable d'état, c'est `internal` |
| Sans licence SPDX, le contrat ne compile pas | C'est seulement un avertissement |
| Corrompre demande 51 % des **nœuds** | En PoW, c'est 51 % de la **puissance de calcul** |
| 1 Gas = 0,0045 Ether | Pas de taux fixe : le prix du gaz varie |
| Ethereum en transition vers PoS | Transition terminée en septembre 2022 |

## 11. Teste-toi sans regarder

1. Définis la blockchain et donne ses trois propriétés.
2. Explique en quatre étapes pourquoi elle est inviolable.
3. Compare blockchain publique, privée, hybride et de consortium.
4. Compare PoW et PoS.
5. UTXO ou comptes : quelle différence ?
6. À quoi sert le gaz ?
7. Quel est le rôle du MSP, des canaux et du chaincode ?
8. `require`, `assert`, `revert` : quand utiliser chacun ?
9. Écris le contrat Coin de mémoire en 15 minutes.
10. Quel consensus pour un consortium de 10 banques, et pourquoi ?

**Piste pour la question 10** (posée en fin de cours) : PBFT ou PoA. Les banques sont connues et peu nombreuses, donc pas besoin de minage. On gagne en rapidité et en énergie, et PBFT tolère des nœuds malveillants.
