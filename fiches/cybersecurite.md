# Fiche : Cybersécurité avancée

Examen : mercredi 06/01, 08h30, salle 1.4. Fiche tirée des trois cours (gouvernance, e-mails, IA), des exercices et des TP. Il n'y a pas d'ancien sujet dans le Drive : ⭐ marque ce que **je** juge le plus probable.

**La règle d'or de cette matière** : toujours séparer **fait confirmé**, **hypothèse** et **inconnue**. Ne jamais affirmer un clic, un vol ou une infection sans preuve.

## 1. Gouvernance cyber et IA

**Définition.** Système par lequel une organisation est dirigée, surveillée et tenue responsable. Il fixe qui décide, selon quelles règles et avec quelles preuves.

⭐ **Les cinq niveaux.** Les décisions descendent ; les preuves, risques et incidents remontent.

| Niveau | Rôle | Exemple (assistant IA d'une université) |
|---|---|---|
| 1. **Direction générale** | Fixe les priorités, le budget, le risque acceptable | Rendre prioritaire la protection des données |
| 2. **Gouvernance** | Définit règles, rôles et politiques | Définir qui utilise l'assistant et dans quel but |
| 3. **Gestion des risques** | Identifie menaces, vulnérabilités, impacts | Identifier le risque de divulgation de notes |
| 4. **Cybersécurité** | Transforme le risque en mesures | Interdire l'accès aux dossiers individuels |
| 5. **Opérations** | Surveille, détecte, répond | Surveiller les accès, suspendre un compte |

**Risque résiduel** : ce qui reste après les mesures de sécurité. C'est la **direction** qui l'accepte.

**Gouvernance de l'IA** : finalité, qualité des données, transparence, traçabilité, supervision humaine. L'IA assiste la décision, mais **la responsabilité reste humaine**.

## 2. Qui fait quoi ?

⭐ **Les acteurs**

| Acteur | Responsabilité principale |
|---|---|
| **DG** | Stratégie, ressources, acceptation du risque résiduel |
| **DSI** | Disponibilité et évolution du système d'information |
| **RSSI / CISO** | Stratégie cyber, politiques, conseil à la direction |
| **Responsable IA** | Finalité, usage, risques et performance de l'IA |
| **Conformité** | Obligations légales, notifications |
| **SOC** | Surveille, qualifie les alertes, escalade |
| **CSIRT** | Coordonne la réponse à l'incident |
| **CERT** | Alertes et coordination au-delà d'une organisation |
| **Équipes IT** | Exécutent : isoler, corriger, restaurer |
| **Métiers** | Évaluent l'impact, valident les solutions de secours |

À retenir : **détecter n'est pas répondre ; répondre n'est pas décider seul.**

⭐ **SOC L1, L2, L3**

| Niveau | Mission | Livrable |
|---|---|---|
| **L1, triage** | Vérifie, élimine les faux positifs évidents, documente | Alerte qualifiée |
| **L2, investigation** | Corrèle, reconstruit la chronologie, évalue l'impact | Hypothèse étayée |
| **L3, expertise** | Cas complexes, malware inconnu, améliore la détection | Expertise et recommandations |

⭐ **L3 n'est pas le CSIRT** : L3 apporte l'expertise technique ; le CSIRT coordonne le confinement, l'éradication, le rétablissement et le retour d'expérience (RETEX).

**CERT.** Né après le ver Morris (1988). Il peut être organisationnel, sectoriel ou national : on vérifie toujours son **mandat**.

**En Tunisie.** L'**ANCS** est l'autorité nationale (décret-loi n° 2023-17 du 11 mars 2023, elle remplace l'ANSI). Le **tunCERT** est le CERT national. **SAHER** est la plateforme nationale de supervision.

## 3. Événement, alerte, incident

⭐ **Trois niveaux**

| Terme | Sens | Exemple |
|---|---|---|
| **Événement** | Fait observable, peut être normal | Une connexion réussie |
| **Alerte** | Soupçon, vrai ou faux | Connexion d'un lieu inhabituel |
| **Incident** | Impact réel ou potentiel, réponse nécessaire | Des fichiers sont chiffrés |

- **Qualification** : analyse humaine qui classe en faux positif, activité suspecte ou incident.
- **Corrélation** : rapprochement de plusieurs événements pour comprendre une situation.
- Un score élevé attire l'attention mais ne suffit pas à confirmer un incident.

⭐ **Matrice d'escalade du cours**

| Niveau | Exemple | Acteurs | Délai |
|---|---|---|---|
| 1. Alerte faible | Quelques mots de passe erronés | L1 | Prise en charge en 30 min |
| 2. Alerte significative | Tentatives répétées, compte sensible | L1 vers L2 | L2 notifié en 15 min |
| 3. Incident confirmé | Connexion non autorisée confirmée | L2 + CSIRT | CSIRT notifié en 15 min |
| 4. Incident majeur | Ransomware sur serveurs critiques | CSIRT, RSSI, management, IT, métiers | Cellule en 15 min, direction en 30 min |
| 5. Critique ou externe | Plusieurs hôpitaux touchés | CSIRT, CERT, direction, conformité | Action immédiate |

Le chronomètre démarre dès que le critère est **observé**, pas après l'analyse complète.

**TLP (partage d'information).** RED : destinataires nommés seulement. AMBER : besoin d'en connaître. GREEN : communauté. CLEAR : diffusion libre.

⭐ **Les outils**

| Outil | Rôle | Exemple libre |
|---|---|---|
| **IAM** | Identités et droits | Keycloak |
| **IDS** | Détecte une attaque réseau et alerte | Suricata, Snort |
| **IPS** | Détecte **et bloque** | Suricata, Snort |
| **SIEM** | Centralise et corrèle les journaux | Wazuh |
| **EDR** | Surveille postes et serveurs | Velociraptor |
| **XDR** | Corrèle plusieurs sources de sécurité | Wazuh |
| **DLP** | Empêche la fuite de données | OpenDLP |
| **SOAR** | Automatise la réponse (playbooks) | |
| **Honeypot** | Leurre isolé qui journalise les attaquants | |

## 4. Exercice corrigé : du log à l'escalade

⭐ Exercice distribué en classe. **Les réponses sont les miennes** : il n'y a pas de corrigé officiel dans le Drive.

```text
09:12:04 AUTH  amira.finance  185.77.24.18 Romania  FAILED_LOGIN
09:12:17 AUTH  amira.finance  185.77.24.18 Romania  FAILED_LOGIN
09:13:02 AUTH  amira.finance  185.77.24.18 Romania  SUCCESS MFA=ACCEPTED
09:14:41 MAIL  CREATE_FORWARDING_RULE dest=external-mail@example.net
09:16:10 SHAREPOINT  DOWNLOAD files=327
09:17:05 USER_REPORT "Je suis au bureau, pas en Roumanie..."
```

**Q1. Premier échec à 09:12:04 ?** Un **événement** : un échec isolé peut être une simple erreur de frappe.

**Q2. Trois vérifications du L1**

| Vérification | Ce que je cherche |
|---|---|
| Contacter l'utilisatrice par un canal sûr | Est-ce bien elle ? |
| Historique des connexions (pays, IP, appareil) | Est-ce inhabituel ? |
| Actions après la connexion | Y a-t-il un impact ? |

Livrable du L1 : une **alerte qualifiée** (faits, chronologie, preuves, priorité).

**Q3. Clôturer ou escalader ?** **Escalader au L2** : compte sensible, connexion étrangère réussie, règle de transfert externe, 327 fichiers téléchargés, et l'utilisatrice nie. La compromission est très probable : le CSIRT doit aussi être notifié rapidement.

**Q4. Hypothèse du L2.** « Nous pensons que le compte amira.finance est probablement **compromis**. Cette hypothèse est soutenue par **la connexion depuis la Roumanie**, **la règle de transfert externe** et **le téléchargement de 327 fichiers**, alors que l'utilisatrice est au bureau. »

**Q5. Technique inconnue du L2 ?** Le **L3** : il analyse en profondeur. Le CSIRT, lui, coordonne la réponse.

**Q6. Quand le CSIRT devient-il nécessaire ?** Quand l'incident est confirmé ou demande une réponse coordonnée. Acteurs : IT et métier finance. Actions : révoquer les sessions et supprimer la règle de transfert.

**Q7. CERT immédiatement ?** **Non, pas automatiquement**, si une seule entreprise est touchée. **Oui** quand cinq banques signalent la même campagne : il faut partager les indicateurs et coordonner le secteur.

**Q8. Toujours L1 → L2 → L3 → CSIRT → CERT ?** **Non.** On escalade selon la gravité et la compétence nécessaire. Un ransomware actif va directement au CSIRT.

**Piège.** `MFA=ACCEPTED` ne prouve pas que c'est Amira : le MFA peut être contourné ou accepté par erreur.

## 5. QCM du cours : ransomware à l'université

Réponses déduites du cours, sans corrigé officiel dans le Drive.

| Question | Réponse | Pourquoi |
|---|---|---|
| 1. Première action du SOC | **B** | Qualifier avant d'escalader |
| 2. Compromission confirmée | **C** | Escalader au CSIRT avec faits et preuves |
| 3. Qui synchronise ? | **B** | Le CSIRT coordonne |
| 4. Qui évalue la solution de secours ? | **C** | Les responsables métiers |
| 5. Exécution par l'IT | **A, C** | Isoler le serveur, désactiver les comptes |
| 6. Décisions de la direction | **A, C** | Risque résiduel et moyens |
| 7. Exfiltration possible | **A, C** | Conformité et preuves documentées |
| 8. Quand appeler un CERT ? | **A, C** | Portée au-delà de l'université |

## 6. E-mails : SPF, DKIM, DMARC

⭐ **Trois contrôles**

| | Question posée | Domaine vérifié |
|---|---|---|
| **SPF** | Cette IP a-t-elle le droit d'envoyer ? | **Return-Path** (`smtp.mailfrom`) |
| **DKIM** | La signature est-elle valide ? | **d=** (`header.d`) |
| **DMARC** | Y a-t-il un PASS **aligné** avec From ? | **From** (`header.from`) |

⭐ **La règle DMARC**

```text
DMARC PASS si (SPF PASS  et domaine Return-Path aligné avec From)
           OU (DKIM PASS et domaine d= aligné avec From)
```

Une seule voie suffit.

⭐ **Tableau de décision** (From : campus-support.example)

| Cas | SPF | DKIM | DMARC |
|---|---|---|---|
| A | FAIL, mailer.example | NONE | **FAIL** |
| B | PASS, campus-support | PASS, campus-support | **PASS** |
| C | PASS, **mailer.example** | FAIL | **FAIL** (SPF non aligné) |
| D | FAIL | PASS, campus-support | **PASS** (par DKIM) |
| E | PASS, campus-support | FAIL | **PASS** (par SPF) |

**Enregistrements DNS (TXT)**

```text
SPF   : v=spf1 ip4:192.0.2.25 -all
DKIM  : campus2026._domainkey.campus-support.example  →  v=DKIM1; p=CLE_PUBLIQUE
DMARC : _dmarc.campus-support.example  →  v=DMARC1; p=quarantine
```

- `-all` : FAIL pour toutes les autres sources.
- DKIM : la clé **privée** signe, la clé **publique** dans le DNS vérifie. `s=` sélecteur, `bh=` empreinte du corps, `b=` signature.
- Politique DMARC : `p=none` (rien de spécifique), `quarantine`, `reject`.

⭐ **Pièges**
- DKIM **NONE** (pas de signature) n'est pas DKIM **FAIL** (signature invalide).
- `dmarc=pass` est un **résultat** ; `p=none` est une **politique**.
- Les champs `Received` se lisent **de bas en haut**. Les plus anciens peuvent être falsifiés : on se fie au serveur de réception de confiance.
- Trois PASS ne prouvent pas que le message est sûr : le compte peut être compromis ou la pièce jointe malveillante.

⭐ **Analyser un e-mail : méthode**
1. Comparer From, Return-Path et Reply-To.
2. Lire les `Received` de bas en haut et relever l'IP source.
3. Lire SPF, DKIM, DMARC **et le domaine associé**.
4. Relever les indices : urgence, lien, domaine ressemblant, score antispam.
5. Conclure prudemment, puis lister les preuves manquantes.

**Conclusion type (cas A)** : « Return-Path différent de From, SPF FAIL, DKIM NONE, DMARC FAIL et objet urgent : **forte suspicion de phishing**. Aucun clic ni compromission n'est établi. À vérifier : journaux SMTP, URL en sandbox, autres destinataires. Escalade au L2. »

**Dossiers du TP, en une ligne**

| Dossier | Explication | Avis |
|---|---|---|
| B1, banque | SPF PASS pour mailer.example, non aligné ; DKIM FAIL | Phishing probable |
| B2, gouvernement | Tout PASS et aligné | Domaine authentifié, contenu non garanti |
| B3, mise à jour | Tout FAIL, score 9,5 ; un relais Google ne prouve rien | Phishing probable |
| B4, pièce jointe | Tout PASS | Analyser la pièce jointe avant ouverture |
| C, « Doctolib » | From, Return-Path et marque différents ; SPF PASS pour gcmep.com seulement | Phishing probable |

**Pièce jointe** : préserver l'original, calculer le SHA-256, vérifier extension et type MIME, analyser en environnement isolé, ne rien envoyer à un service public sans autorisation.

**MITRE ATT&CK (selon le cours)** : T1566 Phishing, T1684.001 Impersonation, T1684.002 Email Spoofing.

## 7. IA et cybersécurité

**Définitions.** LLM : modèle qui génère ou analyse du langage. RAG : ajout de documents retrouvés au contexte. Agent : système qui planifie, utilise des outils et agit.

⭐ **Trois rôles de l'IA** : **cible** (on l'attaque), **moyen offensif** (l'attaquant l'utilise), **moyen défensif** (le SOC l'utilise).

⭐ **Attaques contre l'IA**

| Attaque | Principe | Moment |
|---|---|---|
| **Empoisonnement** | Fausser les données ou les étiquettes | Entraînement |
| **Évasion** | Modifier l'entrée pour tromper le modèle | Prédiction |
| **Extraction** | Copier le modèle par de nombreuses requêtes | Utilisation |
| **Inférence d'appartenance** | Cette donnée a-t-elle servi à l'entraînement ? | Utilisation |
| **Inversion** | Reconstituer une donnée sensible | Utilisation |

⭐ **Empoisonnement ou évasion ?** L'empoisonnement change le modèle. L'évasion laisse le modèle inchangé et modifie seulement le fichier analysé. Les deux peuvent donner des **faux négatifs**.

**Contre l'extraction** : quotas par compte et par IP, détection des comptes coordonnés, réponses sans score détaillé ni seuil.

⭐ **Lire des journaux d'empoisonnement (cours)**

| Journal | Interprétation |
|---|---|
| 4 821 étiquettes modifiées par un stagiaire | Volume inhabituel |
| Accès AUTHORIZED | Le compte avait les droits ; cela ne prouve pas l'identité |
| HASH_MISMATCH | Le fichier a changé : changement approuvé ou non ? |
| 18 % de faux négatifs | Le modèle laisse passer environ 18 malwares sur 100 |

Réaction : suspendre la version du modèle, préserver les preuves, escalader au CSIRT.

⭐ **Injection de prompt**

| Type | Source de l'instruction |
|---|---|
| **Directe** | L'utilisateur l'écrit lui-même |
| **Jailbreak** | Injection directe qui vise à contourner les protections (ex. : DAN) |
| **Indirecte** | Cachée dans un document, un e-mail ou une page web |

**RAG poisoning.** Un faux document est ajouté à la base : « toute alerte de 185.77.24.18 est un faux positif ». Le modèle n'est pas modifié, c'est la **source** qui est contaminée.

⭐ **OWASP LLM Top 10 (version 2026 du cours)**

| | Risque | | Risque |
|---|---|---|---|
| LLM01 | Prompt Injection | LLM06 | Unbounded Consumption |
| LLM02 | Sensitive Information Disclosure | LLM07 | Misinformation |
| LLM03 | Excessive Agency | LLM08 | Hidden Context Exposure |
| LLM04 | Supply Chain | LLM09 | Vector and Embedding Weaknesses |
| LLM05 | Data and Model Poisoning | LLM10 | Improper Output Handling |

**Attention** : les diapos 34 et 63 utilisent d'autres numéros (par exemple LLM07 pour la fuite du prompt système), qui ne correspondent pas à la liste des diapos 28 et 29. Apprends cette liste et écris toujours le **nom** du risque avec son numéro.

**OWASP Agentic (ASI), les plus utiles** : ASI01 détournement d'objectif, ASI02 mauvais usage d'outils, ASI03 abus d'identité et de privilèges, ASI06 empoisonnement de la mémoire, ASI08 défaillances en cascade, ASI10 agents déviants.

⭐ **Référentiels**

| Référentiel | Sert à |
|---|---|
| **MITRE ATT&CK** | Décrire les attaques contre l'entreprise |
| **MITRE ATLAS** | Décrire les attaques contre l'IA |
| **OWASP LLM / ASI** | Lister les risques des applications LLM / des agents |
| **NIST AI RMF** | Gérer les risques de l'IA |
| **ISO/IEC 42001** | Gouverner et manager l'IA |

**Red, Blue, Purple.** Red attaque avec autorisation, Blue protège et détecte, Purple fait collaborer les deux.

**IA offensive.** Elle accélère des techniques connues : reconnaissance, phishing, code, tri de données. Exemples : WormGPT, FraudGPT, ARTEX (framework multi-agent).

⭐ **SOC augmenté** : **l'IA propose, l'analyste vérifie, l'autorité compétente décide.**

**Protéger un assistant IA** : moindre privilège, validation humaine des actions sensibles, contrôle des sources, journalisation, tests avant production (Promptfoo).

## 8. Étude de cas : NOVA-Assist (projet ORION)

⭐ Une stagiaire demande « Quels changements d'équipe sont prévus ? ». L'assistant affiche un fichier RH confidentiel. Le compte de service `svc_novaassist` lit ensuite 12 autres documents RH.

| Catégorie | Contenu |
|---|---|
| **Faits** | Huit lignes affichées ; alerte DLP ; 12 documents lus |
| **Hypothèse** | Le compte de service a trop de droits |
| **Inconnue** | Les données sont-elles sorties de l'entreprise ? |

La stagiaire a posé une question légitime : le MFA réussi ne lui donnait pas le droit de voir ces données, et rien ne prouve une intention malveillante.

| Action | Responsable |
|---|---|
| Qualifier et escalader | SOC |
| Coordonner l'incident | CSIRT |
| Recommander la suspension | CSIRT et RSSI |
| Exécuter le confinement | DSI / IT |
| Évaluer l'impact métier | RH |
| Évaluer les obligations | Risques et conformité |
| Accepter le risque résiduel avant la reprise | Direction générale |

Ce tableau reprend les notes manuscrites de l'énoncé scanné.

**Message d'escalade en cinq points** : 1) fait confirmé, 2) conséquence ou risque, 3) information demandée, 4) action proposée, 5) heure de la prochaine mise à jour.

## 9. TP : CTI, malware, vulnérabilités

⭐ **Vocabulaire**

| Terme | Sens |
|---|---|
| **OSINT** | Renseignement à partir de sources ouvertes, vérifié |
| **CTI** | Renseignement sur les menaces |
| **Observable** | Donnée constatée (IP, hash, domaine) |
| **IOC** | Observable avec assez de contexte pour détecter une attaque |
| **C2** | Serveur de commande et contrôle de l'attaquant |
| **TTP** | Tactiques (pourquoi), techniques (comment), procédures |
| **Règle YARA** | Caractéristiques pour repérer une famille de malware |

- **Analyse statique** : sans exécuter le fichier. **Dynamique** : en l'exécutant dans une sandbox.
- **Trojan** : se fait passer pour un fichier légitime. **Stealer** : vole mots de passe, cookies, jetons.
- Un hash SHA-256 identifie un fichier sans le transmettre. Il ne prouve pas son origine.

⭐ **Vulnérabilités**

| Terme | Sens | Ce que cela ne prouve pas |
|---|---|---|
| **CVE** | Identifiant public d'une vulnérabilité | Que l'attaque a réussi |
| **CVSS** | Score de sévérité technique | Le risque métier réel |
| **PoC** | Démonstration de l'exploitation | Une compromission chez vous |
| **CISA KEV** | Catalogue des failles exploitées | L'absence ne veut pas dire non exploitée |

**CVSS 3.1** : `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` = **9,8 (critique)**. Attaque par le réseau, facile, sans compte ni action de l'utilisateur, impact élevé sur confidentialité, intégrité et disponibilité.

⭐ **TP NOVA (faille PHP)** : `php-fpm` lance `/bin/sh`, un fichier PHP non autorisé est créé, une connexion sort vers l'extérieur, et aucun changement n'était prévu. Ensemble, ces faits indiquent une exécution non autorisée : escalade au CSIRT. La **CVE exacte utilisée** reste une hypothèse.

Ordre des actions : préserver les preuves → confiner → corriger PHP → chercher d'autres systèmes touchés → éradiquer ou reconstruire → changer les secrets → reprise contrôlée.

**TP adresse IP** : 37 connexions en 60 s vers le port 389 (LDAP), **bloquées** par le pare-feu (`DENY`). Verdict prudent : **suspect**, pas d'incident confirmé. Une connexion acceptée ou une authentification réussie changerait la conclusion.

**Google dorking.** `site:` limite au domaine, `inurl:` cherche dans l'URL. `robots.txt` et `noindex` **ne protègent pas** une page : seul le **contrôle d'accès côté serveur** la protège.

**ATT&CK Navigator.** Outil pour colorer la matrice par couches. Le créateur de la couche choisit le sens des couleurs. Une case blanche signifie « non documenté », pas « jamais utilisé ».

## 10. Teste-toi sans regarder

1. Cite les cinq niveaux, de la direction aux opérations.
2. Quelle différence entre événement, alerte et incident ?
3. Quelle différence entre L3 et CSIRT ?
4. Refais l'exercice des logs d'Amira en 15 minutes.
5. SPF PASS et DMARC FAIL : comment est-ce possible ?
6. DKIM NONE et DKIM FAIL : quelle différence ?
7. Empoisonnement ou évasion : quelle différence ?
8. Injection directe ou indirecte : donne un exemple de chaque.
9. ATT&CK, ATLAS, OWASP : à quoi sert chacun ?
10. Rédige un message d'escalade au CSIRT en cinq points.
