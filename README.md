# Formation Linux et Terminal — EDEM-110, Phase 1

> **Le programme passe avant le calendrier. La maîtrise passe avant la vitesse.**

Formation suivie avec Claude comme professeur particulier (formateur senior et administrateur système Linux). Elle fait partie d'**EDEM-110**, dont la Phase 1 se termine, à titre indicatif, le **27 février 2027**.

---

## 1. Objectif

Devenir **autonome** dans un environnement Linux utilisé par les développeurs et les ingénieurs : comprendre le système, manipuler les fichiers, les utilisateurs, les permissions, les processus et les services en ligne de commande, et savoir expliquer chaque étape plutôt que copier des commandes.

Cette compétence est un socle pour le parcours visé : **Data Engineering**, **systèmes distribués** et **architecture logicielle**.

À la fin de la formation, je dois être capable de :

- comprendre l'architecture générale de Linux ;
- utiliser efficacement le terminal et naviguer dans le système de fichiers ;
- créer, modifier, déplacer et supprimer des fichiers en sécurité ;
- gérer utilisateurs, groupes et permissions ;
- installer et gérer des logiciels ;
- manipuler processus et services ;
- comprendre les bases du réseau et utiliser SSH ;
- écrire des scripts Bash simples et automatiser des tâches ;
- préparer un environnement pour Python, PostgreSQL et Docker ;
- comprendre les bases de l'administration d'un serveur Linux.

---

## 2. Organisation (principes EDEM-110)

| Élément | Règle |
|---|---|
| **Durée de la Phase 1** | Environ 3 mois, indicatif. Fin prévue le 27 février 2027 |
| **Retard** | On décale le calendrier et on continue, sans précipitation |
| **Projet pratique** | Après chaque groupe de **deux leçons** |
| **Séance d'exercices** | Chaque **vendredi ou samedi**, difficulté progressive |
| **Projet transversal** | À la fin de chaque mois, en lien avec les autres matières |
| **Archivage** | Projets documentés et archivés dans les dépôts GitHub correspondants |

**Niveaux d'exercices de la séance hebdomadaire :**

1. Application directe.
2. Réflexion et résolution de problèmes.
3. Exercices combinant plusieurs notions.
4. Petits défis pratiques.

---

## 3. Environnement de travail

- **Système :** Ubuntu 26.04.1 LTS sous **WSL 2**, sur Windows.
- **Shell :** Bash.
- **Éditeurs :** Nano, puis introduction à Vim.
- **Complément :** machine virtuelle Linux, utile à partir des services et de SSH.
- **Dossier de travail :** `~` (dossier personnel Linux). On évite `/mnt/c` et `/mnt/d` pour les exercices risqués.
- **Dossier d'entraînement :** `~/lab-linux`.

---

## 4. Méthode pédagogique

**Structure d'une leçon :**

1. Objectifs pédagogiques
2. Explication théorique
3. Définitions
4. Présentation des commandes
5. Options et arguments importants
6. Démonstration dans le terminal
7. Exercices pratiques
8. Mise en situation réelle
9. Évaluation
10. Bilan des acquis

**Principes :**

- Ne jamais accélérer un cours pour tenir le calendrier.
- Ne jamais considérer une notion comme acquise sans vérification.
- Privilégier la pratique, la réflexion et la compréhension.
- Revenir sur les notions insuffisamment maîtrisées.
- Faire les manipulations moi-même avant les corrections ; chaque erreur est expliquée précisément.
- Garder une vision globale : Linux sert Docker, Git, SQL et Python.

**Sécurité (obligatoire) :**

- Comprendre une commande **avant** de l'exécuter.
- Avant tout `rm` : `pwd`, `ls` sur la cible, relire la commande, préférer `rm -i`.
- Pas de `sudo` sans comprendre ce qu'il autorise.
- Manipulations risquées uniquement dans un environnement de test.
- Jamais de mot de passe, de clé ou de fichier `.env` dans un dépôt GitHub.

---

## 5. Évaluation

- Exercices de **compréhension** et **cas d'étude**.
- **16/20** pour valider une leçon ou une semaine.
- Les **parties fausses** sont exploitées : chaque erreur devient un exercice de reprise ciblé, puis un nouveau test sur ce point précis.
- Les réponses de compréhension s'écrivent par écrit : savoir expliquer fait partie de la compétence.

---

## 6. Programme

### Mois 1 — Fondamentaux de Linux et du terminal

#### Semaine 1 — Découverte de Linux et prise en main du terminal
Linux, distributions, architecture, shell, terminal, Bash, structure du système de fichiers, chemins absolus et relatifs.
Commandes : `pwd`, `ls`, `cd`, `clear`, `man`, `help`, `history`, `whoami`, `hostname`, `uname`.

#### Semaine 2 — Gestion des fichiers et répertoires
`mkdir`, `touch`, `cp`, `mv`, `rm`, `rmdir`, `cat`, `less`, `head`, `tail`, `file`, `stat`, `find`, `locate`, `grep`, redirections, pipelines, caractères génériques, compression avec `tar`, `gzip` et `zip`.

#### Semaine 3 — Utilisateurs, groupes et permissions
`useradd`, `usermod`, `userdel`, `passwd`, `groupadd`, `groups`, `id`, `chmod`, `chown`, `chgrp`, permissions symboliques et numériques, `sudo`, `/etc/passwd`, `/etc/group`, permissions spéciales.

#### Semaine 4 — Logiciels et système
APT (`update`, `upgrade`, `install`, `remove`), `dpkg`, variables d'environnement, `PATH`, fichiers de configuration, Nano et Vim, `df`, `du`, `free`, informations système, journaux système.

### Mois 2 — Administration, réseau et automatisation

#### Semaine 5 — Processus et services
PID, PPID, `ps`, `top`, `htop`, `pgrep`, `kill`, `pkill`, jobs, signaux, `systemd`, `systemctl`, `journalctl`, planification avec `cron`.

#### Semaine 6 — Réseaux et accès distant
Adresse IP, masque, passerelle, DNS, ports, TCP/UDP, `ping`, `ip`, `ss`, `curl`, `wget`, `traceroute`, SSH, clés SSH, SCP, SFTP, sécurisation élémentaire.

#### Semaine 7 — Bash et automatisation
Scripts `.sh`, shebang, variables, arguments, conditions, boucles, fonctions, codes de retour, gestion d'erreurs, tests de fichiers, entrées utilisateur, expressions régulières, sauvegardes, planification avec `cron`.

#### Semaine 8 — Administration pratique et projet final
Environnement de développement complet : organisation des dossiers, utilisateurs et groupes, permissions, Python, PostgreSQL, services, accès SSH sécurisé, scripts Bash, sauvegarde automatisée, analyse des journaux, vérification des services, documentation.

---

## 7. Projets

| Projet | Contenu | État |
|---|---|---|
| **Projet 1 — Administration de fichiers** | Arborescence professionnelle, organisation, permissions adaptées, recherche, archivage | À faire |
| **Projet 2 — Administration d'un environnement Linux** | Utilisateurs, groupes, logiciels, services, processus | À faire |
| **Projet 3 — Automatisation d'un serveur de développement** | Scripts Bash : sauvegardes, vérification de services, journaux d'exécution | À faire |
| **Projet final** | Intégration des huit semaines | À faire |

Chaque projet est **documenté** (quoi, pourquoi, comment le reproduire) et archivé sur GitHub.

---

## 8. Suivi de progression

| Élément | État |
|---|---|
| Diagnostic initial (12 nov 2026) | Fait |
| Installation de WSL 2 et Ubuntu | Fait |
| **Semaine 1**, Leçon 1 (Linux, shell, arborescence) | Étudiée |
| **Semaine 1**, Leçon 2 (s'orienter, documentation) | Étudiée |
| **Semaine 1**, Laboratoire 1 | Fait. Semaine 1 validée sur démonstration en terminal |
| **Semaine 2**, Leçon 3 (fichiers et répertoires) | Validée, 17/20 (4 déc 2026) |
| **Semaine 2**, Leçon 4 (recherche, redirections, archives) | Cours envoyé. Exercices à faire |
| Projet 1 | Pas encore commencé |

### Fichiers de cours

- `linux-lecon-01-shell-et-arborescence.md`
- `linux-lecon-02-orientation-et-documentation.md`
- `linux-lecon-03-fichiers-et-repertoires.md`
- `linux-lecon-04-recherche-redirections-archives.md`

---

## 9. Points à consolider

D'après les évaluations déjà réalisées :

- Écrire les commandes **en entier**, avec leurs arguments.
- Distinguer **chemin absolu** (commence par `/`) et **chemin relatif**, et vérifier avec `pwd`.
- Lire le **message d'erreur** en entier avant de relancer une commande.
- Respecter la méthode de **vérification avant `rm`**.
- Répondre **par écrit** aux questions de compréhension.

---

## 10. Liens avec le reste du parcours

| Matière | Lien avec Linux |
|---|---|
| **Docker** | Un conteneur est un Linux minimal ; processus, ports, permissions et variables d'environnement |
| **Git** | Terminal, fichiers cachés (`.gitignore`, `.env`), SSH |
| **SQL / PostgreSQL** | Installation, service systemd, sauvegardes, journaux |
| **Python** | Environnement de développement, scripts, planification |

---

## 11. English corner

| English | Français |
|---|---|
| kernel | noyau |
| shell | interpréteur de commandes |
| prompt | invite de commande |
| path (absolute / relative) | chemin |
| working directory | dossier courant |
| home directory | dossier personnel |
| hidden file | fichier caché |
| case-sensitive | sensible à la casse |
| flag / option | option |
| wildcard | caractère générique |
| redirect | rediriger |
| pipe | tube |
| to overwrite | écraser |
| man page | page de manuel |
| logs | journaux |
| repository (repo) | dépôt |
| milestone | étape clé |


### Semaine 2 — 17 déc 2026
- Leçon 3 (fichiers et répertoires) : validée, 17/20.
- Leçon 4 (recherche, redirections, archives) : validée, 16,5/20, après reprise.
- Atelier archives et compression : en cours (Niveaux 1 et 2 travaillés).
- Points à consolider : phrases écrites, option `-f` de `tar`, vérification avant `diff`.
- Prochaine étape : Projet 1 (administration de fichiers).