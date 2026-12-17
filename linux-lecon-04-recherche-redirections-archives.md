# Formation Linux et Terminal — Leçon 4
## Rechercher, rediriger, enchaîner et archiver (Semaine 2, partie 2)

---

## 1. Objectifs pédagogiques

À la fin de cette leçon, tu sauras :

- désigner plusieurs fichiers d'un coup avec les **caractères génériques** ;
- **rechercher des fichiers** (`find`, `locate`) et **du contenu** (`grep`) ;
- **rediriger** la sortie d'une commande vers un fichier (`>`, `>>`, `2>`) ;
- **enchaîner** des commandes avec le tube `|` ;
- **archiver et compresser** (`tar`, `gzip`, `zip`) ;
- **vérifier avant d'agir** : afficher, tester, puis exécuter.

---

## 2. Théorie

### 2.1 Les caractères génériques (*wildcards*)

Avant d'exécuter une commande, **le shell remplace** les motifs génériques par la liste des noms qui correspondent. La commande reçoit donc déjà la liste finale.

| Motif   | Signification                                    | Exemple            |
| ------- | ------------------------------------------------ | ------------------ |
| `*`     | N'importe quelle suite de caractères (même vide) | `*.log`            |
| `?`     | Exactement un caractère                          | `?.txt`            |
| `[abc]` | Un caractère parmi `a`, `b` ou `c`               | `fichier[123].txt` |
| `[a-z]` | Un caractère dans l'intervalle                   | `[0-9]*`           |

Remarques :

- `*` ne correspond **pas** aux fichiers cachés (ceux qui commencent par un point).
- Pour empêcher le remplacement, mets le motif entre **guillemets simples** : `'*.log'`.
- **Avant** une commande destructive, affiche d'abord ce que le motif désigne : `ls *.log` ou `echo *.log`.

### 2.2 Les flux standard

Chaque commande dispose de trois canaux :

| Canal | Numéro | Rôle | Par défaut |
|---|---|---|---|
| `stdin` | 0 | Entrée | Le clavier |
| `stdout` | 1 | Sortie normale | L'écran |
| `stderr` | 2 | Messages d'erreur | L'écran |

### 2.3 Les redirections

| Syntaxe | Effet |
|---|---|
| `commande > fichier` | Écrit la sortie dans `fichier` en **écrasant** son contenu |
| `commande >> fichier` | **Ajoute** la sortie à la fin de `fichier` |
| `commande < fichier` | Lit l'entrée depuis `fichier` |
| `commande 2> fichier` | Écrit uniquement les **erreurs** dans `fichier` |
| `commande 2> /dev/null` | Jette les erreurs |
| `commande &> fichier` | Sortie et erreurs dans le même fichier |

Le fichier `/dev/null` est un « trou noir » : tout ce qu'on y envoie disparaît.

**Danger :** `>` écrase le fichier **sans prévenir**, et crée un fichier si le nom n'existe pas. Une faute de frappe après un `>` crée un fichier au nom inattendu.

### 2.4 Le tube (*pipe*) `|`

Le tube envoie la **sortie** d'une commande vers l'**entrée** de la suivante :

```
ls /etc | wc -l
```

Ici, `ls /etc` liste les éléments et `wc -l` compte les lignes : on obtient le nombre d'éléments de `/etc`. On peut enchaîner autant de commandes que nécessaire.

---

## 3. Les commandes

### `echo`

Affiche un texte. Combiné avec `>` et `>>`, il permet de créer de petits fichiers.

```
echo "première ligne" > journal.log
echo "deuxième ligne" >> journal.log
```

### `wc`, `sort`, `uniq`

| Commande | Rôle |
|---|---|
| `wc -l fichier` | Compte les lignes (`-w` les mots, `-c` les octets) |
| `sort fichier` | Trie les lignes |
| `uniq` | Supprime les lignes identiques **consécutives** (`-c` les compte). S'utilise donc après `sort` |

### `find` : chercher des fichiers

Syntaxe générale : `find [où chercher] [critères] [action]`

| Critère | Effet |
|---|---|
| `-name "*.txt"` | Nom correspondant (sensible à la casse) |
| `-iname "*.txt"` | Idem, sans tenir compte de la casse |
| `-type f` / `-type d` | Fichiers / dossiers |
| `-size +1M` | Plus grand que 1 Mo |
| `-mtime -1` | Modifié il y a moins d'un jour |
| `-maxdepth 1` | Ne descend pas plus d'un niveau |

```
find ~/lab-linux -name "*.log"
find ~ -maxdepth 1 -type f
```

**Actions dangereuses :** `-delete` supprime ce qui correspond, `-exec` lance une commande sur chaque résultat. **Règle :** lance toujours `find` d'abord **sans** action pour voir la liste, puis seulement ensuite avec l'action.

### `locate`

Cherche un nom dans une **base de données** d'index : très rapide, mais la base peut être périmée (elle est mise à jour par `updatedb`). Sur une installation minimale, `locate` peut ne pas être installé : nous verrons l'installation de logiciels en Semaine 4. En attendant, `find` suffit.

### `grep` : chercher du contenu

Syntaxe : `grep [options] "motif" fichier`

| Option | Effet |
|---|---|
| `-i` | Ignore la casse |
| `-n` | Affiche le numéro de ligne |
| `-c` | Compte les lignes qui correspondent |
| `-v` | Inverse : lignes qui **ne** correspondent **pas** |
| `-r` | Recherche récursive dans un dossier |
| `-l` | Affiche seulement les noms de fichiers qui contiennent le motif |
| `-E` | Expressions régulières étendues (approfondies en Semaine 7) |

```
grep -n "root" /etc/passwd
grep -ci "error" journal.log
```

Mets toujours le motif **entre guillemets** : ça évite que le shell le transforme.

### Archiver et compresser

Une **archive** regroupe plusieurs fichiers en un seul. La **compression** réduit la taille. `tar` archive, `gzip` compresse, et on les combine souvent.

**`tar`**

| Option | Sens |
|---|---|
| `-c` | Créer une archive |
| `-x` | Extraire |
| `-t` | Lister le contenu sans extraire |
| `-z` | Compresser/décompresser avec gzip |
| `-v` | Mode bavard (affiche les fichiers traités) |
| `-f` | Nom du fichier d'archive (toujours **juste avant** le nom) |
| `-C dossier` | Extraire dans ce dossier |

```
tar -czvf sauvegarde.tar.gz mon-dossier/      # créer
tar -tzf sauvegarde.tar.gz                    # lister, sans extraire
mkdir restaure
tar -xzvf sauvegarde.tar.gz -C restaure       # extraire dans "restaure"
```

**`gzip` / `gunzip`**

`gzip fichier` **remplace** le fichier par `fichier.gz`. Avec `-k`, l'original est conservé. `gunzip fichier.gz` décompresse.

**`zip` / `unzip`**

`zip -r archive.zip dossier/` crée un zip. `unzip -l archive.zip` liste, `unzip archive.zip -d destination` extrait. Ces outils peuvent ne pas être installés : on les installera en Semaine 4. Pour l'instant, travaille avec `tar` et `gzip`.

---

## 4. Démonstration (illustrative)

```
alice@pc:~/lab-linux$ mkdir s2 && cd s2
alice@pc:~/lab-linux/s2$ touch a.txt b.txt c.log
alice@pc:~/lab-linux/s2$ ls *.txt
a.txt  b.txt
alice@pc:~/lab-linux/s2$ echo "INFO demarrage" > journal.log
alice@pc:~/lab-linux/s2$ echo "ERROR disque plein" >> journal.log
alice@pc:~/lab-linux/s2$ grep -n "ERROR" journal.log
2:ERROR disque plein
alice@pc:~/lab-linux/s2$ ls | wc -l
4
alice@pc:~/lab-linux/s2$ cd ..
alice@pc:~/lab-linux$ tar -czvf s2.tar.gz s2/
alice@pc:~/lab-linux$ tar -tzf s2.tar.gz
```

---

## 5. Sécurité

- `>` **écrase** sans prévenir. Vérifie le nom du fichier après le `>`, et préfère `>>` quand tu veux ajouter.
- `rm *` supprime **tout** ce que `*` désigne dans le dossier courant. Fais d'abord `ls *` et vérifie `pwd`.
- `find ... -delete` et `find ... -exec rm` : toujours sans action d'abord.
- `tar -x` **écrase** les fichiers existants du même nom. Liste l'archive avec `tar -t`, et extrais dans un dossier **vide** avec `-C`.
- Les noms de fichiers étranges créés par erreur (espaces, `$`, `^C`) se manipulent avec des guillemets **simples** et `rm -i`.
- Reste dans `~/lab-linux` pour les exercices. Jamais dans `/mnt/c` ou `/mnt/d`.

---

## 6. Exercices

Tape tout toi-même, en entier, dans `~/lab-linux`. Garde la trace des commandes et des réponses du terminal. **Pour les questions de compréhension, écris ta réponse en une ou deux phrases.**

1. Crée `~/lab-linux/s2`, place-toi dedans, puis crée avec **une seule commande** `touch` les cinq fichiers `a.txt`, `b.txt`, `c.log`, `d.log`, `notes.md`.
2. Avec un caractère générique, liste **uniquement** les fichiers `.log`. Puis liste les fichiers dont le nom est **une seule lettre** suivie de `.txt`.
3. Crée `journal.log` avec trois lignes : `INFO demarrage`, `ERROR disque plein`, `INFO arret`. Utilise `>` pour la première, `>>` pour les autres. Affiche-le avec `cat`. **Question :** que se serait-il passé si tu avais utilisé `>` pour les trois ?
4. Compte les lignes de `/etc/passwd`. Puis affiche les lignes qui contiennent `/bin/bash`, puis **combien** il y en a.
5. Avec un tube, compte les éléments de `/etc`, puis affiche seulement les 5 premiers noms.
6. Avec `find`, liste tous les fichiers `.log` de `~/lab-linux`, puis seulement les **dossiers** de `~/lab-linux`.
7. Avec `grep`, affiche les lignes de `journal.log` qui contiennent `error` (**sans tenir compte de la casse**), avec leur numéro de ligne.
8. Lance `ls /dossier-inexistant` en envoyant l'erreur dans `erreurs.txt`, puis affiche ce fichier. Relance la commande en jetant l'erreur dans `/dev/null`. **Question :** quelle différence observes-tu à l'écran ?
9. Archive `~/lab-linux/s2` dans `~/lab-linux/s2.tar.gz`. **Liste** son contenu **sans l'extraire**. Crée `~/lab-linux/restaure` et extrais l'archive dedans avec `-C`.
10. Compresse `journal.log` avec `gzip` en **conservant l'original**, puis compare les tailles avec `ls -lh`.

---

## 7. Mise en situation

Tu es responsable d'un petit serveur et tu dois produire un rapport d'erreurs.

1. Crée un fichier `serveur.log` d'au moins 8 lignes mélangeant `INFO`, `WARN` et `ERROR`.
2. Compte le nombre de lignes `ERROR`.
3. Enregistre uniquement les lignes `ERROR` dans `erreurs.log`.
4. Archive les deux fichiers dans `rapport.tar.gz`, puis liste l'archive.
5. **Question :** pourquoi liste-t-on l'archive avant de l'extraire sur un serveur réel ?

---

## 8. Évaluation

- Les exercices 1 à 10 comptent pour la note. Il faut **8 sur 10** pour atteindre 80 %.
- Les questions de compréhension se répondent **par écrit**, en une ou deux phrases.
- La mise en situation est notée à part.
- À l'issue de la leçon, une **évaluation globale de la Semaine 2** (leçons 3 et 4) a lieu, avec 80 % requis.

---

## 9. Fiche à retenir

- `*` et `?` sont remplacés **par le shell** avant l'exécution : affiche d'abord, puis agis.
- `>` écrase, `>>` ajoute, `2>` capture les erreurs, `/dev/null` les jette.
- `|` enchaîne : la sortie de gauche devient l'entrée de droite.
- `find` cherche des **fichiers** (par nom, type, taille, date). `grep` cherche du **contenu**.
- `find` : toujours sans `-delete` d'abord.
- `tar -czvf` crée, `tar -tzf` liste, `tar -xzvf ... -C dossier` extrait.
- `gzip -k` garde l'original.
- Lis le message d'erreur, regarde la réalité avec `pwd` et `ls`, change **une seule chose**, puis relance.
