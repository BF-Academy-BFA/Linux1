# Formation Linux et Terminal — Leçon 1
## Linux, le shell et l'arborescence (Semaine 1)

---

## 1. Objectifs pédagogiques

À la fin de cette leçon, tu sauras :

- expliquer ce qu'est Linux, une distribution, un shell, un terminal ;
- lire un prompt ;
- comprendre l'arborescence Linux ;
- distinguer chemin **absolu** et chemin **relatif** ;
- utiliser `pwd`, `ls` et `cd` correctement.

---

## 2. Théorie

### 2.1 Linux, distribution, Ubuntu

- **Linux** est un **noyau** (*kernel*) : la partie qui dialogue avec le matériel (processeur, mémoire, disque).
- Une **distribution** assemble ce noyau avec des outils, un gestionnaire de paquets et souvent une interface graphique. Exemples : Ubuntu, Debian, Fedora.
- **Ubuntu** est une distribution basée sur Debian. C'est notre distribution de référence.
- **Windows** est un système d'exploitation complet, avec son propre noyau.

### 2.2 Les couches d'un système Linux

```
Applications (Python, PostgreSQL, VS Code...)
Shell et utilitaires (Bash, ls, grep...)
Noyau Linux (kernel)
Matériel (CPU, RAM, disque)
```

Le noyau gère le matériel. Le shell te permet de lui donner des ordres. Les programmes passent par le noyau pour tout ce qui touche au matériel.

### 2.3 Terminal, shell, Bash

| Terme | Définition |
|---|---|
| **Terminal** | La fenêtre où tu tapes et lis du texte (Windows Terminal, par exemple) |
| **Shell** | Le programme qui interprète tes commandes (Bash, zsh, PowerShell) |
| **Bash** | Le shell par défaut d'Ubuntu |

Le terminal est l'écran et le clavier. Le shell est celui qui comprend ce que tu écris.

### 2.4 Lire un prompt

```
alice@pc:~/projets$
```

- `alice` : l'utilisateur
- `pc` : le nom de la machine
- `~/projets` : le dossier courant
- `$` : utilisateur normal. Un `#` signifierait **root** (administrateur) : attention.

### 2.5 L'arborescence

Linux n'a pas de lecteurs `C:` ou `D:`. Tout est dans **un seul arbre** qui part de la racine `/`.

| Dossier | Rôle |
|---|---|
| `/` | La racine, sommet de l'arbre (à ne pas confondre avec l'utilisateur `root`) |
| `/home` | Dossiers personnels des utilisateurs |
| `/etc` | Fichiers de configuration |
| `/var` | Données variables (journaux dans `/var/log`) |
| `/usr` | Programmes et bibliothèques |
| `/bin` | Commandes essentielles |
| `/tmp` | Fichiers temporaires |
| `/root` | Dossier personnel de root |
| `/mnt/c` | Sous WSL, **ton disque C: Windows** |

Le caractère `~` désigne **ton dossier personnel** (par exemple `/home/alice`).

### 2.6 Trois règles à retenir

1. Linux est **sensible à la casse** : `Notes.txt` et `notes.txt` sont deux fichiers différents. `Home` n'est pas `home`.
2. Un fichier **caché** commence par un point (`.bashrc`).
3. Il n'y a pas de lettres de lecteurs.

### 2.7 Chemins absolu et relatif

- **Absolu** : commence par `/`. Valable de n'importe où.
  Exemple : `/home/alice/documents`
- **Relatif** : ne commence pas par `/`. Part de l'endroit où tu es.
  - `.` : le dossier courant
  - `..` : le dossier parent

**Test rapide :** si le chemin ne commence pas par `/`, il est relatif.

**Lire un chemin absolu :** de gauche à droite, depuis la racine. Chaque `/` signifie « descends d'un niveau ».
`/var/log/apache2` : racine → `var` → `log` → `apache2`.

---

## 3. Les commandes

### `pwd` (print working directory)

Affiche le chemin absolu du dossier courant.

### `ls` (list)

Liste le contenu d'un dossier.

| Option | Effet |
|---|---|
| `-l` | Format long (droits, propriétaire, taille, date) |
| `-a` | Inclut les fichiers cachés |
| `-h` | Tailles lisibles (avec `-l`) |

Les options se combinent : `ls -la`, `ls -lah`.

### `cd` (change directory)

| Commande | Effet |
|---|---|
| `cd /var/log` | Va vers un chemin absolu |
| `cd ..` | Remonte d'un niveau |
| `cd ~` ou `cd` | Revient dans ton dossier personnel |
| `cd -` | Revient au dossier précédent |

**Exemple :** depuis `/home/alice/projets`, pour aller dans `/home/alice/documents` :

- Absolu : `cd /home/alice/documents`
- Relatif : `cd ../documents`

---

## 4. Démonstration (illustrative)

```
alice@pc:~$ pwd
/home/alice
alice@pc:~$ cd /var/log
alice@pc:/var/log$ cd ..
alice@pc:/var$ cd -
/var/log
```

---

## 5. Exercices

Réponds par écrit. Écris toujours les commandes **en entier**, comme tu les taperais.

1. Quel est le chemin absolu de `~` pour l'utilisateur `bob` ?
2. Tu es dans `/var/log`. Écris le chemin **absolu** et le chemin **relatif** vers `/var/www`.
3. Tu es dans `/home/alice/projets/web/css`. Où arrives-tu après `cd ../..` ?
4. Écris la commande pour lister **tous** les fichiers, **cachés compris**, en **format long** avec tailles lisibles.
5. Vrai ou faux : `Notes.txt` et `notes.txt` sont le même fichier sous Linux. Justifie.
6. Pourquoi `ls` n'affiche-t-il pas `.bashrc` ? Comment le voir ?

---

## 6. Mise en situation

On te donne accès à un serveur que tu ne connais pas. **Quelles commandes tapes-tu pour t'orienter**, et dans quel ordre ?

---

## 7. Évaluation

Les questions 1 à 6 comptent pour la note. Il faut 5 sur 6 pour atteindre 80 %. La mise en situation est notée à part.

---

## 8. Sécurité

Sous WSL, `/mnt/c` est ton vrai disque Windows. Ce que tu supprimes là-bas est supprimé de Windows. On n'y fait aucune manipulation risquée.

---

## 9. Fiche à retenir

- Linux = noyau. Ubuntu = distribution.
- Terminal = fenêtre. Shell = interpréteur. Bash = le shell d'Ubuntu.
- `/` = racine. `~` = dossier personnel.
- Chemin absolu : commence par `/`. Sinon, relatif.
- Linux fait la différence entre majuscules et minuscules.
- `ls -la` = tout lister (cachés inclus) avec le détail.
- `pwd` pour savoir où tu es, avant toute action sensible.

### Erreurs fréquentes

- Oublier le `/` initial d'un chemin absolu (`Home/bob` au lieu de `/home/bob`).
- Écrire `cd /log/apache2` au lieu de `cd /var/log/apache2` : un chemin absolu donne **tous** les niveaux depuis la racine.
- Écrire `ls -a` quand on veut le détail : il manque `-l`.
- Écrire `cd ../ssh` en croyant que c'est un chemin absolu : il ne commence pas par `/`, il est relatif.
