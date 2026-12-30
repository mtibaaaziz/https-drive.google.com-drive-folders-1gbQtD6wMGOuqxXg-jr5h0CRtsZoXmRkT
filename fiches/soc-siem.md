# Fiche : SOC & SIEM

Examen : jeudi 07/01, 08h30, salle 1.4. Fiche tirée des deux cours (SOC et SIEM, gestion des incidents) et des TP. Il n'y a pas d'ancien sujet dans le Drive : ⭐ marque ce que **je** juge le plus probable.

**Déjà vu en Cybersécurité** : L1/L2/L3, CSIRT, événement/alerte/incident, TLP. Relis les sections 2 et 3 de cette fiche-là.

## 1. Le SOC

⭐ **Définition.** Centre des opérations de sécurité : une équipe qui surveille 24h/24 et 7j/7 les ordinateurs, le réseau, le cloud et les comptes, pour détecter les incidents et y répondre rapidement.

**Triade CIA** : confidentialité, intégrité, disponibilité.

⭐ **Trois piliers**

| Pilier | Contenu |
|---|---|
| **Personnel** | Analystes qualifiés, formation, plusieurs niveaux |
| **Processus** | Identifier, enquêter, prioriser, répondre et résoudre |
| **Technologie** | SIEM, collecteurs, surveillance réseau, forensique, honeypots |

⭐ **Cinq fonctions** : 1) surveillance et analyse, 2) détection et réponse aux incidents, 3) renseignement sur les menaces, 4) gestion des vulnérabilités, 5) signalement et communication.

**Les équipes**

| Équipe | Rôle |
|---|---|
| **Bleue** | Défend : SIEM, triage, réponse, forensique, chasse, durcissement |
| **Rouge** | Attaque avec autorisation : reconnaissance, exploits, phishing |
| **Violette** | Fait collaborer rouge et bleue pour améliorer la détection |

Le cours ajoute **jaune** (architecture sécurisée, conformité et accès) et **verte** (correctifs, amélioration continue).

**Rôles** : analyste SOC, analyste réponse à incident, ingénieur, analyste de vulnérabilités, analyste Threat Intelligence, Threat Hunter, testeur d'intrusion.

## 2. Menaces et modèles d'attaque

**Acteurs** : États-nations, menace interne (employés, prestataires), chaîne d'approvisionnement.

**APT** (menace persistante avancée) : adversaire avancé, comme un État ou un groupe criminel organisé. Un même groupe a plusieurs noms selon l'éditeur : APT37 est aussi ScarCruft.

⭐ **TTP**

| | Question | Exemple |
|---|---|---|
| **Tactique** | Quel objectif ? | Découverte (Discovery) |
| **Technique** | Comment, en général ? | T1057, découvrir les processus |
| **Procédure** | Comment, concrètement ? | `Get-Process` dans PowerShell |

⭐ **Cyber Kill Chain** (Lockheed Martin, 2011)

| Étape | Exemple |
|---|---|
| 1. Reconnaissance | Scan, OSINT |
| 2. Préparation de l'arme | Créer un document piégé |
| 3. Livraison | E-mail de phishing |
| 4. Exploitation | Exécution du code, faille |
| 5. Installation | Backdoor, tâche planifiée |
| 6. Commande et contrôle (C2) | Communication avec l'attaquant |
| 7. Actions sur objectifs | Vol de données, chiffrement |

⭐ **Kill Chain ou ATT&CK ?**

| Cyber Kill Chain | MITRE ATT&CK |
|---|---|
| 7 étapes | Matrice détaillée de tactiques et techniques |
| **Linéaire** | **Non linéaire** |
| Vue d'ensemble | Détection, chasse, émulation d'adversaire |

**Limites d'ATT&CK** : il ne montre ni l'intention ni l'ordre des actions. Utilisé comme simple liste à cocher, il donne un faux sentiment de sécurité.

⭐ **Pyramide de la douleur** (David Bianco). Plus on monte, plus l'attaquant souffre quand on bloque l'indicateur.

| Niveau (de bas en haut) | Difficulté pour l'attaquant |
|---|---|
| 1. Hachages | Faible : changer un octet suffit |
| 2. Adresses IP | Faible : VPN, proxy |
| 3. Noms de domaine | Moyenne : enregistrer un nouveau domaine |
| 4. Artefacts réseau et hôte | Moyenne : modifier scripts et chemins |
| 5. Outils | Élevée : réécrire ou remplacer l'outil |
| 6. **TTP** | **Maximale** : changer toute sa méthode |

Conclusion à écrire : il faut privilégier la détection des **comportements** (outils et TTP).

## 3. IOC et chasse aux menaces

⭐ **IOC ou IOA ?** **IOC** (compromission) : traces de ce qui s'est passé, après l'attaque. **IOA** (attaque) : activité observée pendant l'attaque.

| IOC atomique | IOC comportemental |
|---|---|
| Donnée unique : IP, domaine, hash | Schéma d'activité dans le temps |
| Facile à bloquer | Demande une analyse |

⭐ **Traiter les IOC en sept étapes** : normaliser → valider et dédupliquer → contextualiser et enrichir → corréler → prioriser → agir ou partager → améliorer en continu.

⭐ **Threat hunting.** Recherche **proactive** de menaces cachées, à partir d'une **hypothèse**, sans attendre une alerte. Le SOC classique, lui, réagit aux alertes.

⭐ **Trois niveaux de renseignement**

| Niveau | Contenu | Public |
|---|---|---|
| **Tactique** | Indicateurs, signatures | Analystes SOC |
| **Opérationnel** | TTP des adversaires | Ingénieurs de détection, chasse |
| **Stratégique** | Tendances, effets sur l'activité | Direction |

**Plateformes** : **MISP** (événements et attributs à partager), **OpenCTI** (graphe fondé sur STIX), **OTX** (pulses communautaires).

## 4. Le SIEM

⭐ **Définition.** Security Information and Event Management : centralise les journaux de toutes les sources, les corrèle et génère des alertes. C'est le cœur technique du SOC.

⭐ **Cinq fonctions** : collecte, normalisation, corrélation, alerte, rapports et tableaux de bord.

⭐ **Fonctionnement de Wazuh**

| Étape | Composant |
|---|---|
| 1. Collecte sur les machines | **Agent** et autres sources |
| 2. Ingestion, décodage, normalisation | **Manager** |
| 3. Analyse, règles, corrélation | **Manager** |
| 4. Stockage et indexation | **Indexer** |
| 5. Visualisation et alertes | **Dashboard** |
| 6. Actions automatiques | **Réponse active** |

**Collecte** : agents, Syslog ou API. Une file tampon absorbe les pannes et les pics. Prévoir une alerte si une source devient silencieuse.

**Normalisation** : schéma commun (utilisateur, machine, IP, action, résultat). On garde le journal brut, l'heure d'origine, le fuseau et l'heure d'ingestion.

**Qualité des journaux** : complétude, fiabilité du parsing, latence, test de bout en bout. Un tableau de bord vide peut signaler une **panne de collecte**, pas l'absence d'attaque.

⭐ **Signature ou anomalie ?**

| Signature | Anomalie |
|---|---|
| Compare à des modèles connus | Repère un écart au comportement normal |
| Bonne pour les attaques connues | Peut trouver des attaques inconnues |
| Rate les nouvelles attaques | Demande plus d'investigation |
| Ex. : Snort, ModSecurity | Ex. : UEBA |

⭐ **SOC traditionnel ou SOC basé sur l'IA ?**

| | Traditionnel | Avec IA |
|---|---|---|
| Détection | Règles et signatures | Apprentissage automatique |
| Réponse | Manuelle, tickets | Triage et réponse automatisés (SOAR) |
| Comportement | Limité | UEBA |

⭐ **SIEM ou SOAR ?** Le **SIEM** détecte et corrèle. Le **SOAR** automatise la réponse avec des playbooks : enrichir, ouvrir un ticket, isoler. Les actions à fort impact exigent un périmètre, des contrôles et un retour arrière.

## 5. Règles de détection

⭐ **Cas du cours : password spraying (T1110.003)**
- **Principe** : une origine essaie quelques mots de passe sur **beaucoup de comptes**. La force brute classique vise surtout un seul compte.
- **Règle d'exemple** : en 10 minutes, au moins 20 comptes distincts en échec depuis une même IP.
- **Corrélation** : chercher ensuite un succès depuis cette IP.
- **Limites** : VPN et NAT (faux positifs), attaque lente ou répartie sur plusieurs IP (faux négatifs).

⭐ **Événements Windows à connaître**

| ID | Sens |
|---|---|
| **4624** | Connexion réussie |
| **4625** | Échec de connexion |
| **4688** | Création d'un processus |
| **4104** | Bloc de script PowerShell |
| **5140** | Accès à un partage réseau |

⭐ **Règle Sigma.** Description portable d'une détection, écrite en YAML, puis convertie pour le SIEM cible. Exemple que j'ai écrit pour le comportement du TP 1 :

```yaml
title: Decouverte de processus avec PowerShell
status: test
logsource:
    product: windows
    category: ps_script
detection:
    selection:
        ScriptBlockText|contains: 'Get-Process'
    condition: selection
falsepositives:
    - Administration legitime
level: low
tags:
    - attack.discovery
    - attack.t1057
```

⭐ **Réduire les faux positifs** : ajuster seuil, fenêtre et contexte ; préférer une **exception précise** à une exclusion globale ; lui donner une raison, un propriétaire et une **date d'expiration** ; rejouer ensuite les tests d'attaque.

⭐ **Trier une alerte**
1. Lire l'événement brut et la logique de la règle.
2. Vérifier l'heure, le compte, l'IP, la machine.
3. Pivoter vers les autres sources et construire une chronologie.
4. Tenir compte de la criticité métier.
5. Décider : confirmer, escalader ou clôturer, **avec justification**.

## 6. Réponse à incident

⭐ **Cycle en six étapes**

| Étape | Exemple |
|---|---|
| 1. **Préparation** | Plan, outils, contacts, exercices |
| 2. **Détection et analyse** | Qualifier l'alerte, déclarer l'incident |
| 3. **Confinement** | Isoler le poste, bloquer l'IP |
| 4. **Éradication** | Supprimer le malware, corriger la faille |
| 5. **Rétablissement** | Restaurer, valider, surveiller |
| 6. **Retour d'expérience** | AAR, causes profondes, améliorations |

**Escalade** : selon la **gravité**, mais aussi pour obtenir une **expertise** manquante.

**Cloud** : le client n'a pas accès à tous les journaux. Il associe le fournisseur à la collecte des preuves.

⭐ **Communication** : qui reçoit quoi, quand et par quel canal. Séparer faits, incertitudes, impact et actions.
- **Hors bande** : canal distinct du réseau compromis, car l'attaquant peut lire la messagerie.
- **RGPD** : notifier l'autorité si possible en **72 heures** après avoir pris connaissance d'une violation présentant un risque pour les personnes.

⭐ **Rapport technique ou AAR ?**

| Rapport après incident | AAR (retour d'expérience) |
|---|---|
| Ce qui s'est passé | Comment l'équipe a répondu |
| Chronologie, IOC, preuves, risque résiduel | Points forts, difficultés, actions à mener |

L'AAR se fait **sans chercher de coupable**. Chaque action a un responsable et une date.

⭐ **RCA (causes profondes).** Méthodes : cinq pourquoi, diagramme d'Ishikawa, analyse causale de la chronologie, arbre de défaillances. *Exemple* : vol d'identifiants → phishing réussi → filtre insuffisant et pas de sensibilisation.

**Passation d'équipe** : identifiant, gravité, état, actions faites, tâches ouvertes, preuves, risques, décisions en attente.

## 7. Indicateurs et calculs

⭐ **Les délais moyens**

| Indicateur | De | À |
|---|---|---|
| **MTTD** | Début de l'incident | Détection |
| **MTTR** | Détection | Confinement |
| **MTTRm** | Confinement | Fin de la remédiation |
| **MTTC** | Détection | Clôture du dossier |

Le cours précise que ces bornes varient selon les organisations : **écris toujours les bornes que tu utilises**. Pour MTTRm, le départ au confinement est ma lecture du schéma.

⭐ **Exercice type (inventé pour t'entraîner)**

| | Début | Détection | Confinement | Remédiation | Clôture |
|---|---|---|---|---|---|
| Incident 1 | 08:00 | 08:30 | 09:30 | 12:00 | 14:30 |
| Incident 2 | 10:00 | 11:30 | 12:00 | 16:00 | 17:30 |

- MTTD = (30 + 90) / 2 = **60 min**
- MTTR = (60 + 30) / 2 = **45 min**
- MTTRm = (150 + 240) / 2 = **195 min**, soit 3 h 15
- MTTC = (360 + 360) / 2 = **360 min**, soit 6 h

⭐ **Vrais et faux positifs**

| | Menace présente | Pas de menace |
|---|---|---|
| **Alerte** | Vrai positif (VP) | Faux positif (FP) |
| **Pas d'alerte** | Faux négatif (FN) | Vrai négatif (VN) |

Le **faux négatif** est le plus dangereux : la menace passe sans être vue.

⭐ **Formules**

```text
Taux de vrais positifs = VP / (VP + FN)    menaces réellement détectées
Taux de faux positifs  = FP / (FP + VN)    cas bénins qui alertent
Précision              = VP / (VP + FP)    alertes justifiées
```

*Exemple* : VP = 80, FN = 20, FP = 40, VN = 860.
- Taux de vrais positifs = 80 / 100 = **80 %**
- Taux de faux positifs = 40 / 900 = **4,4 %**
- Précision = 80 / 120 = **66,7 %**

Piège : ne pas confondre précision (sur les **alertes**) et taux de vrais positifs (sur les **menaces**).

⭐ **Dimensionner le stockage** (exemple du cours)

```text
Volume par jour = EPS × taille d'un événement × 86 400
5 000 × 500 octets × 86 400 = 216 Go par jour, avant compression
```

Pour 90 jours : 216 × 90 = 19 440 Go, soit environ 19,4 To.

## 8. Formats, encodages et sandbox

⭐ **Décodage ou parsing ?** Le **décodage** rend le contenu lisible (Base64 → texte). Le **parsing** extrait les champs (IP, date, action).

| Encodage | Indice |
|---|---|
| **Base64** | Lettres, chiffres, parfois `=` à la fin |
| **URL** | `%2F` représente `/` |
| **Hexadécimal** | Chiffres et lettres de A à F |
| **gzip** | Compression, commence par `1F 8B` |

Encoder n'est **pas chiffrer** : il n'y a pas de clé. **CyberChef** décode avec des « recettes ». *Exemple du cours* : `VGhlQ2F0SW5UaGVIYXQ=` donne `TheCatInTheHat`.

**Lire une ligne de journal web**

```text
192.168.1.5 - - [12/Jan/2026:03:14:22] "POST /login" 401
```

IP source, date, méthode, chemin, code. **401** : échec d'authentification. Une seule ligne ne prouve pas une attaque : on cherche la répétition.

| Format | À reconnaître |
|---|---|
| **JSON** | Paires clé-valeur, accolades, guillemets doubles |
| **XML** | Balises imbriquées |
| **YAML** | Indentation, sans accolades en général |
| **EVTX** | Journal Windows **binaire** |

⭐ **Exercice du cours : corriger ce JSON**

```text
{ "host": "localhost"        ← virgule manquante
  "port": 8080,
  "use_tls": true, }         ← virgule en trop
```

```json
{
  "host": "localhost",
  "port": 8080,
  "use_tls": true
}
```

⭐ **Sandbox.** Environnement isolé où l'on exécute un fichier pour l'observer (analyse **dynamique**). Exemples : Cuckoo (libre), Joe Sandbox.
- On observe processus, fichiers, registre, réseau.
- **Évasion** : le malware peut détecter la machine virtuelle, attendre ou exiger un clic.
- Aucun comportement visible **ne prouve pas** que le fichier est sûr.

## 9. Ce qu'il faut retenir des TP

⭐ **TP 1, Wazuh**
- Filtre : `agent.name:"WIN-SERV2012" AND rule.id:"91815"`
- `rule.id` identifie la **règle**, pas une preuve unique. La preuve, c'est l'événement JSON avec son heure et sa machine.
- `rule.level` : niveau donné par Wazuh. Un niveau élevé ne prouve pas une attaque.
- Plusieurs alertes peuvent venir d'**une seule** activité.
- `Get-Process` → T1057, tactique Discovery. Usage légitime possible : administration.
- **SCA** : contrôle de configuration. Un score faible ne prouve ni CVE ni intrusion.

⭐ **TP 2, analyse de logs : la méthode**
- Distinguer heure d'**activité**, d'**ingestion** et d'**analyse**. Tout convertir en **UTC**.
- *Exemple* : 09:06 en UTC+1 donne 08:06 UTC. Ingestion à 08:21 UTC : retard de 15 min.
- **DHCP** : vérifier qui avait l'IP **à l'heure des faits**, pas plus tard.
- **PID et PID parent** : relient document → PowerShell → archive.
- 4624 prouve une connexion et 5140 un accès au partage, pas la lecture ou le vol d'un fichier.
- 25 Mo sortants chiffrés ne prouvent pas que `export.zip` est parti : on ne voit pas le contenu.
- Périmètre en trois colonnes : **confirmé, suspecté, inconnu**.

⭐ **Message d'escalade en six lignes (modèle)**

```text
Priorité : élevée. Ticket IR-2026-014.
Faits : facture ouverte sur PC-COMPTA-07, puis PowerShell et création d'une archive.
Impact possible : données clients du partage Facturation.
Inconnue : le contenu envoyé vers l'extérieur n'est pas confirmé.
Action demandée : valider l'isolement du poste et préserver les preuves.
Prochain point : 09:30 UTC.
```

⭐ **TP 6, Autopsy**
- Travailler sur une **copie**, garder l'original intact, calculer le **SHA-256** avant et après.
- Même SHA-256 : contenu identique, même si le nom change. Cela ne prouve pas qu'il est inoffensif.
- **Source logique** : dossiers et fichiers. On ne peut pas y retrouver des fichiers supprimés non fournis.
- L'extension peut mentir : on vérifie la **signature**.

| Format | Premiers octets |
|---|---|
| PDF | `25 50 44 46 2D` (`%PDF-`) |
| PNG | `89 50 4E 47 0D 0A 1A 0A` |

- `DENY` au pare-feu : tentative bloquée. L'exfiltration **n'est pas démontrée**.

## 10. Teste-toi sans regarder

1. Cite les trois piliers et les cinq fonctions du SOC.
2. Dessine la pyramide de la douleur et explique le sommet.
3. Cite les sept étapes de la Kill Chain avec un exemple chacune.
4. Compare Kill Chain et ATT&CK.
5. Cite les composants de Wazuh et leur rôle.
6. Écris une règle de détection du password spraying et ses limites.
7. Cite les six étapes de la réponse à incident.
8. VP = 45, FN = 5, FP = 15, VN = 935 : calcule les trois taux.
9. 2 000 EPS de 600 octets : quel volume par jour ?
10. Rédige un message d'escalade en six lignes.

**Réponses 8 et 9** : taux de vrais positifs 45/50 = 90 % ; taux de faux positifs 15/950 ≈ 1,6 % ; précision 45/60 = 75 %. Volume : 2 000 × 600 × 86 400 = 103,68 Go par jour.
