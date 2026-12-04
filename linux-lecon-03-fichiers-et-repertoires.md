# Formation Linux et Terminal — Leçon 3
## Créer, copier, déplacer, lire et supprimer des fichiers (Semaine 2, partie 1)

---

## 1. Objectifs pédagogiques

À la fin de cette leçon, tu sauras :

- créer des dossiers et des fichiers (`mkdir`, `touch`) ;
- copier, déplacer et renommer (`cp`, `mv`) ;
- supprimer **en sécurité** (`rm`, `rmdir`) ;
- lire le contenu d'un fichier (`cat`, `less`, `head`, `tail`) ;
- obtenir des informations sur un fichier (`file`, `stat`) ;
- te protéger des erreurs classiques : espaces, guillemets, suppressions irréversibles.

---

## 2. Théorie

### 2.1 Tout est fichier

Sous Linux, presque tout est représenté par un fichier ou un dossier : documents, programmes, configurations, et même des périphériques.

- Une **extension** (`.txt`, `.py`) est une convention pour les humains et les outils. Linux ne s'y fie pas pour savoir ce qu'est un fichier : c'est la commande `file` qui analyse le contenu.
- Les noms sont **sensibles à la casse**.
- Un nom qui commence par `.` est **caché**.
- Évite les **espaces** et les caractères spéciaux dans les noms : `mon_fichier.txt` plutôt que `mon fichier.txt`.

### 2.2 Travailler dans un bac à sable

Toutes les manipulations de cette leçon se font dans **un dossier d'entraînement** : `~/lab-linux`. Tu ne manipules jamais en dehors, et surtout pas dans `/mnt/c` (ton vrai disque Windows).

### 2.3 Pas de corbeille

La commande `rm` **ne passe pas par une corbeille**. Ce qui est supprimé est perdu. D'où la méthode de sécurité ci-dessous.

### 2.4 Méthode de sécurité avant toute suppression

1. `pwd` : où suis-je ?
2. `ls` (ou `ls -la`) sur la cible : qu'est-ce qui va partir ?
3. Relire la commande **caractère par caractère** (une espace de trop change tout).
4. Utiliser `rm -i` (demande confirmation) plutôt que `rm -f`.
5. Jamais de `sudo` pour supprimer, sauf si tu as vérifié le contexte.

---

## 3. Les commandes

### `mkdir` (make directory)

Crée un dossier.

| Option | Effet |
|---|---|
| `-p` | Crée aussi les dossiers parents manquants, sans erreur si le dossier existe |
| `-v` | Affiche ce qui est créé |

```
mkdir rapports
mkdir -p projet/src/utils
```

Sans `-p`, `mkdir projet/src/utils` échoue si `projet/src` n'existe pas.

### `touch`

Crée un **fichier vide** s'il n'existe pas. S'il existe, met à jour sa date de modification.

```
touch notes.txt
touch a.txt b.txt c.txt
```

### `cp` (copy)

Copie un fichier ou un dossier : `cp source destination`.

| Option | Effet |
|---|---|
| `-i` | Demande confirmation avant d'écraser |
| `-r` | Récursif : nécessaire pour copier un **dossier** |
| `-v` | Affiche ce qui est copié |

```
cp notes.txt notes-backup.txt
cp -r projet projet-sauvegarde
```

### `mv` (move)

Déplace **ou renomme** : `mv source destination`.

| Option | Effet |
|---|---|
| `-i` | Demande confirmation avant d'écraser |
| `-v` | Affiche ce qui est déplacé |

```
mv notes.txt documents/        # déplace
mv notes.txt idees.txt         # renomme
```

**Piège :** si la destination existe déjà, `mv` l'**écrase sans prévenir**, sauf avec `-i`.

### `rm` (remove)

Supprime des fichiers. **Irréversible.**

| Option | Effet |
|---|---|
| `-i` | Demande confirmation pour chaque élément |
| `-r` | Récursif : supprime un dossier et tout son contenu |
| `-f` | Force, sans confirmation, sans erreur : **dangereux** |
| `-v` | Affiche ce qui est supprimé |

```
rm -i notes.txt
rm -ri vieux-projet
```

`rm -rf` supprime sans confirmer : à n'utiliser que quand tu es **certain** de la cible, après `pwd` et `ls`.

### `rmdir`

Supprime un dossier **vide uniquement**. Si le dossier contient quelque chose, `rmdir` refuse : c'est un garde-fou volontaire.

### `cat`

Affiche le contenu d'un fichier (le concatène sur l'écran).

```
cat /etc/os-release
```

Utile pour les petits fichiers. Pour un fichier long, préfère `less`.

### `less`

Affiche un fichier page par page (un « lecteur »).

| Touche | Effet |
|---|---|
| Espace | Page suivante |
| `b` | Page précédente |
| `/mot` puis Entrée | Cherche `mot` |
| `n` | Occurrence suivante |
| `q` | Quitte |

### `head` et `tail`

- `head -n 5 fichier` : les 5 premières lignes.
- `tail -n 5 fichier` : les 5 dernières lignes.
- `tail -f fichier` : suit un fichier en direct (utile pour les journaux). `Ctrl+C` pour arrêter.

Sans `-n`, les deux affichent 10 lignes.

### `file`

Indique la **nature** d'un fichier d'après son contenu.

```
file /bin/ls
```

### `stat`

Affiche les **métadonnées** : taille, dates (modification, accès, changement), droits, propriétaire, numéro d'inode.

```
stat notes.txt
```

---

## 4. Espaces et caractères spéciaux

Le shell sépare les arguments par des **espaces**. Donc :

```
touch mon fichier.txt        # crée DEUX fichiers : "mon" et "fichier.txt"
touch "mon fichier.txt"      # crée UN fichier
```

Règles de quoting :

- Les **guillemets simples** `'...'` protègent tout : le contenu est pris tel quel.
- Les **guillemets doubles** `"..."` protègent les espaces, mais le shell interprète encore `$`, `` ` `` et `\`.
- Pour un nom contenant `$`, utilise donc des **guillemets simples**.
- Un nom qui commence par `-` peut être pris pour une option. Écris `rm -i -- '-nom'` ou `rm -i ./-nom`.

**Auto-complétion :** la touche **Tab** complète les noms de fichiers. Elle évite les fautes de frappe : prends l'habitude de l'utiliser.

---

## 5. Démonstration (illustrative)

```
alice@pc:~$ mkdir -p lab-linux/projet/src
alice@pc:~$ cd lab-linux/projet
alice@pc:~/lab-linux/projet$ touch src/main.py
alice@pc:~/lab-linux/projet$ ls src
main.py
alice@pc:~/lab-linux/projet$ cp src/main.py src/main-backup.py
alice@pc:~/lab-linux/projet$ mv src/main-backup.py .
alice@pc:~/lab-linux/projet$ ls
main-backup.py  src
alice@pc:~/lab-linux/projet$ rmdir src
rmdir: failed to remove 'src': Directory not empty
```

Le dernier message n'est pas un bug : `rmdir` refuse de supprimer un dossier non vide.

---

## 6. Exercices

Tape les commandes **toi-même, en entier**, dans `~/lab-linux`. Garde la trace de ce que tu tapes et de ce que le terminal répond.

1. Depuis ton dossier personnel, crée en **une seule commande** l'arborescence `lab-linux/projet/src` et `lab-linux/projet/docs`.
2. Place-toi dans `~/lab-linux/projet`. Avec des chemins **relatifs**, crée `docs/notes.txt` et `src/main.py`.
3. Copie `docs/notes.txt` vers `src/notes-backup.txt`. Vérifie avec `ls`.
4. Renomme `src/main.py` en `src/app.py`. Puis déplace `src/notes-backup.txt` dans `~/lab-linux`.
5. Affiche le contenu de `/etc/os-release`. Que t'apprend-il sur ta distribution ?
6. Affiche les **3 premières** lignes puis les **3 dernières** lignes de `/etc/passwd`.
7. Utilise `file` sur `/bin/ls` et sur `~/lab-linux/projet/src/app.py`. Que constates-tu pour chacun ?
8. Utilise `stat` sur `app.py`. Quelle est sa taille ? Pourquoi ?
9. Essaie `rmdir` sur `~/lab-linux/projet/src`. Que se passe-t-il, et pourquoi ?
10. Écris la commande **la plus sûre** pour supprimer `~/lab-linux/projet`, et indique ce que tu vérifies **avant** de la lancer.

---

## 7. Mise en situation

Tu veux sauvegarder un projet avant de le modifier, puis nettoyer proprement.

1. Crée une copie complète de `~/lab-linux/projet` sous le nom `~/lab-linux/projet-sauvegarde`.
2. Vérifie que la copie contient les mêmes fichiers.
3. Supprime l'original **avec confirmation**, puis vérifie qu'il a disparu.

Sur un vrai serveur, quelle erreur de frappe serait la plus grave à cette étape, et comment l'évites-tu ?

---

## 8. Évaluation

- Les exercices 1 à 10 comptent pour la note. Il faut **8 sur 10** pour atteindre 80 %.
- Les réponses sont jugées sur la **commande complète** et sur ta capacité à expliquer ce qu'elle fait.
- La mise en situation est notée à part.

---

## 9. Sécurité

- `rm` n'a pas de corbeille. `rm -rf` ne demande rien.
- Une **espace en trop** peut changer la cible : `rm -rf dossier /tmp` supprime `dossier` **et** `/tmp`.
- Ne travaille jamais dans `/mnt/c` pour tes exercices.
- Ne lance **jamais** `sudo rm -rf` sur un chemin que tu n'as pas affiché avec `ls` d'abord.
- Dans les noms avec `$`, utilise les guillemets **simples**.

---

## 10. Fiche à retenir

- `mkdir -p` crée toute une arborescence.
- `touch` crée un fichier vide. `cp -r` copie un dossier. `mv` déplace **et** renomme.
- `rmdir` = dossier vide seulement. `rm -r` = dossier avec contenu.
- `rm -i` demande confirmation. `rm -f` ne le fait pas.
- `cat` pour un petit fichier, `less` pour un long, `head`/`tail` pour le début et la fin.
- `file` regarde le contenu, `stat` donne les métadonnées.
- Avant `rm` : `pwd`, `ls`, relire, `-i`.
- Un espace sépare les arguments : mets des guillemets pour les noms avec espaces.
