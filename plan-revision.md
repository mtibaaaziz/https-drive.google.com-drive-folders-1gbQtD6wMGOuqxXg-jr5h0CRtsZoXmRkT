# Plan de révision : ARSI 3e année, semestre 1 (2026/2027)

Établi à partir du calendrier des examens et des cours du Drive.

## Examens (salle 1.4)

| Date | Horaire | Matière | Volume de cours dans le Drive |
|---|---|---|---|
| Lun 04/01 | 08h30-10h30 | Architecture logicielle avancée | 5 PDF (env. 130 p.) + 6 ateliers |
| Lun 04/01 | 11h00-13h00 | Blockchain | 1 support de 200 diapos |
| Mer 06/01 | 08h30-10h30 | Cybersécurité avancée | 3 cours (env. 175 p.) + TP |
| Jeu 07/01 | 08h30-10h30 | SOC & SIEM | 2 cours (env. 125 p.) + TP |
| Ven 08/01 | 08h30-10h30 | QoS | 4 chapitres (env. 70 p.) + TD |
| Sam 09/01 | 11h00-13h00 | CCNAS | 3 modules (env. 130 p.) + exposés + TP |
| Lun 11/01 | 08h30-10h30 | DevSecOps | 3 supports (env. 65 p.) |
| Mar 12/01 | 08h30-10h30 | Pentesting | 9 cours Moodle (env. 410 p.) |
| Mar 12/01 | 11h00-13h00 | IELTS 3 | Stratégies + tests Cambridge |

## Planning jour par jour

Matin 09h-12h, après-midi 14h-17h, soir 19h-21h. Coche au fur et à mesure.

### Mercredi 30/12
- [ ] Soir : lire les deux anciens examens d'Architecture, sans répondre, pour repérer le niveau attendu

### Jeudi 31/12
- [ ] Matin : **Architecture**, PDF 01 Maven, 02 Présentation de Spring, 03 Spring IoC
- [ ] Après-midi : **Blockchain**, diapos 1 à 75 (fondamentaux, types, smart contracts, Hardhat, Ethereum, cryptographie)
- [ ] Soir : repos

### Vendredi 01/01
- [ ] Matin : **Architecture**, PDF 04 Architectures logicielles, 05 Persistance
- [ ] Après-midi : **Blockchain**, diapos 76 à 135 (Hyperledger, DApps, consensus, évolutivité, confidentialité)
- [ ] Soir : **CCNAS**, modules 1 à 3 en lecture rapide

### Samedi 02/01
- [ ] Matin : **Architecture**, ateliers 04 Thymeleaf, 05 REST, 06 Spring Security. Écrire un contrôleur et un template à la main
- [ ] Après-midi : **Blockchain**, diapos 136 à 184 (Solidity, Ballot V1 à V3, modificateurs, événements, sécurité, tests)
- [ ] Soir : **Cybersécurité**, chapitre 1 Gouvernance

### Dimanche 03/01
- [ ] Matin : **Architecture**, examen « Soir » 2025-26 en 2 h, sans documents, puis correction
- [ ] Après-midi : **Blockchain**, relire un contrat Solidity ligne par ligne, puis check-list (diapos 192 à 198)
- [ ] Soir : relire les deux fiches, se coucher tôt

### Lundi 04/01 : EXAMENS Architecture (08h30) et Blockchain (11h00)
- [ ] 16h-18h : **Cybersécurité**, cours investigation e-mail (SPF, DKIM, DMARC)
- [ ] Soir : **SOC & SIEM**, « Cours SOC 1 », première moitié

### Mardi 05/01
- [ ] Matin : **Cybersécurité**, cours Cyber et IA (attaques contre l'IA, prompt injection, RAG poisoning, MITRE ATLAS)
- [ ] Après-midi : **Cybersécurité**, Exercice 1, TP IP CTI, TP malware, cas ORION
- [ ] Soir : fiche Cybersécurité

### Mercredi 06/01 : EXAMEN Cybersécurité (08h30)
- [ ] Après-midi : **SOC & SIEM**, fin du « Cours SOC 1 », puis « Gestion des incidents »
- [ ] Soir : TP 1 Wazuh, TP 2 Logs, TP 6 Autopsy, puis fiche

### Jeudi 07/01 : EXAMEN SOC & SIEM (08h30)
- [ ] Après-midi : **QoS**, chapitres 1 à 4, exercices du chapitre 2, TD du chapitre 4
- [ ] Soir : questions d'examen des chapitres 2 et 3, puis fiche

### Vendredi 08/01 : EXAMEN QoS (08h30)
- [ ] Après-midi : **CCNAS**, modules 4 à 6, 8 à 10 et IPS (11-12)
- [ ] Soir : corrigés AAA local, TACACS+/RADIUS, ACL, ZPF, ASA. Réécrire les commandes

### Samedi 09/01 : EXAMEN CCNAS (11h00)
- [ ] 08h-10h : fiche CCNAS
- [ ] 15h-18h : **Pentesting**, cours 1 à 3 (introduction, réseaux, Linux)

### Dimanche 10/01
- [ ] Matin : **DevSecOps**, Intro DevOps, Git, Docker
- [ ] Après-midi : **Pentesting**, cours 4 Reconnaissance, 5 Scan et énumération
- [ ] Soir : **DevSecOps**, labs Docker Compose et GitLab, puis fiche

### Lundi 11/01 : EXAMEN DevSecOps (08h30)
- [ ] Après-midi : **Pentesting**, cours 6 OWASP Top 10, 7 Mots de passe, 9 Metasploit, 10 Rapport
- [ ] 19h-20h : **IELTS**, plan d'un essai de type « discussion », pièges True/False/Not Given
- [ ] 20h-21h : fiche Pentesting

### Mardi 12/01 : EXAMENS Pentesting (08h30) et IELTS (11h00)

## À maîtriser par matière

**Architecture.** Questions présentes dans les deux sujets 2025-26 :
- tableau de définitions sur la persistance (4 points), avec Repository, JPA, Hibernate, JDBC, JpaRepository, @Entity, EntityManager, FetchType.EAGER côté « Jour », et une autre liste côté « Soir » (DAO, ORM, Hibernate, @Query, etc.) ;
- Spring IoC et injection de dépendances ;
- description Maven d'un projet, trois dépendances, différence entre dépendance et plugin ;
- méthodes requêtes de Spring Data, avec un exemple ;
- code d'un contrôleur Spring MVC (insertion).

Aussi posé dans un seul des deux : MVC et 3-tiers, limites du SSR, validation d'un formulaire, template Thymeleaf affichant une liste.

**Blockchain.** Types de blockchain, consensus, cryptographie, structure d'Ethereum, Hyperledger Fabric. Savoir lire et écrire un contrat Solidity simple.

**Cybersécurité.** Événement, alerte ou incident ; rôles L1, L2, L3, CSIRT, CERT ; escalade ; lecture d'en-têtes SPF/DKIM/DMARC ; attaques contre les LLM ; qualification d'une IP ou d'un fichier.

**SOC & SIEM.** Rôles du SOC, Pyramid of Pain, Cyber Kill Chain, ATT&CK, IOC, règles Sigma, faux positifs, calculs MTTD et MTTR, retour d'expérience, TLP.

**QoS.** Calculs de délai, gigue, perte et disponibilité (MTBF, MTTR) ; IntServ et DiffServ ; RSVP PATH/RESV ; DSCP, 802.1p, MPLS TC ; policing et shaping ; frontière de confiance.

**CCNAS.** SSH, niveaux de privilège et vues CLI, AAA, Syslog/NTP/SNMPv3, ACL et masques génériques, ZPF en 5 étapes, IDS et IPS, ASA.

**DevSecOps.** Culture DevOps, branches et merge requests, image et conteneur, conteneur et VM, commandes Docker, ports, volumes, Dockerfile, Compose, GitLab Runner.

**Pentesting.** Autorisation écrite et périmètre, reconnaissance passive et active, états des ports Nmap, énumération SMB et HTTP, OWASP Top 10, stockage des mots de passe, Metasploit, structure du rapport.

**IELTS.** Structure PEEL, essai de 250 mots en 40 minutes, trois parties du Speaking, gestion du temps en Reading.

## À vérifier auprès des enseignants ou camarades

- **Architecture** : documents autorisés ou non ? Le sujet « Jour » 2025-26 les autorisait, le sujet « Soir » non. Le sujet « Jour » est celui des GLID, pas des ARSI.
- **Cybersécurité** : le Drive contient les chapitres 1, 5 et IA. Y a-t-il des chapitres 2 à 4 ?
- **Pentesting** : le cours 8 est absent du dossier Moodle.
- **DevSecOps** : les supports passent de 01 à 03, puis à 07. Les autres ont-ils été vus ?
- **CCNAS** : pas d'exposé sur le module 7 (AAA). Utiliser les corrigés AAA, et regarder dans `SUPPORT_PDF_ANG.rar`.

## Si tu prends du retard

1. Garde toujours les anciens sujets, TD et corrigés avant la relecture du cours.
2. Pentesting : lis seulement les versions Moodle 1 à 5. Les PDF Classroom traitent les mêmes thèmes, en anglais.
3. Gestion de projets et Sécurité Web ne sont pas dans ce calendrier : laisse-les de côté.
