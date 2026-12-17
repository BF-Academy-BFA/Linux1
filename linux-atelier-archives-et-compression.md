# Atelier — Archives et compression (`tar`, `gzip`, `zip`)

Formation Linux · EDEM-110, Phase 1 · Complément de la Leçon 4 (Semaine 2)

---

## 1. Objectif

À la fin de cet atelier, tu sauras :

- distinguer **archiver** (regrouper) et **compresser** (réduire la taille) ;
- créer, **lister** et **extraire** des archives avec `tar`, en sécurité ;
- compresser et décompresser avec `gzip`, en maîtrisant ce qui arrive à l'original ;
- prédire ce qu'une commande va faire et **diagnostiquer** ses erreurs ;
- sauvegarder, restaurer (même partiellement) et **vérifier** le résultat ;
- inspecter une archive reçue **avant** de l'extraire.

Durée estimée : 2 à 3 heures.

---

## 2. Règles de travail

1. Tout se fait dans `~/lab-linux/atelier-archives`. Jamais dans `/mnt/c` ni `/mnt/d`.
2. Avant chaque commande : `pwd`. Après chaque commande : `ls` ou `tar -t` pour **constater** le résultat.
3. Pour les exercices marqués 🔮, **écris ta prédiction avant d'exécuter**, puis compare avec le résultat et explique l'écart.
4. Les réponses écrites tiennent en une ou deux phrases.
5. Envoie ta trace en **texte copié depuis le terminal**, avec tes commandes et leurs sorties.
6. Pas de corrections avant ton envoi. Si tu bloques, demande un **indice**.
7. Lis le message d'erreur en entier avant de relancer.

---

## 3. Rappels (sans solutions)

### 3.1 Archive et compression

| Notion | Rôle | Outils |
|---|---|---|
| **Archive** | Regroupe plusieurs fichiers et dossiers en **un seul** fichier | `tar` |
| **Compression** | Réduit la **taille** d'un fichier | `gzip`, `bzip2`, `xz` |
| **Les deux** | Archive compressée | `tar` avec `-z`, ou `zip` |

`gzip` compresse **un fichier à la fois**. Pour un dossier, on archive d'abord avec `tar`, et la compression s'ajoute avec `-z`.

### 3.2 Anatomie de `tar`

```
tar  <mode> <options>  -f <archive>  [fichiers ou dossiers...]
```

- **Un seul mode** à la fois : `-c` (créer), `-t` (lister), `-x` (extraire).
- `-z` : compression gzip. `-v` : affiche ce qui est traité.
- `-f` : **le mot qui suit est le nom de l'archive**. Il se place donc en **dernier** dans le groupe d'options.
- `-C <dossier>` : travaille dans ce dossier (utile à l'extraction pour choisir la destination).
- Le nom d'archive est un **fichier à créer** : il doit être différent de ce que tu archives.

### 3.3 Extensions courantes

| Extension | Signification |
|---|---|
| `.tar` | Archive non compressée |
| `.tar.gz` ou `.tgz` | Archive compressée avec gzip |
| `.gz` | Un fichier compressé avec gzip |
| `.zip` | Archive compressée au format zip |

L'extension est une **convention** : elle ne prouve rien sur le contenu. La commande `file` regarde le contenu réel.

### 3.4 `gzip`

- `gzip fichier` : crée `fichier.gz` et **supprime** l'original.
- `gzip -k fichier` : garde l'original.
- `gunzip fichier.gz` (ou `gzip -d`) : décompresse.
- `gzip -l fichier.gz` : taille compressée, taille d'origine, taux.

### 3.5 `zip` et `unzip`

`zip -r archive.zip dossier` crée une archive, `unzip -l archive.zip` la liste, `unzip archive.zip -d destination` l'extrait. Ces outils peuvent ne **pas** être installés : vérifie avec `type zip unzip`. S'ils sont absents, les exercices zip sont reportés à la Semaine 4 (installation de logiciels avec APT).

### 3.6 Vérifier

- `ls -lh` : tailles lisibles.
- `tar -tf` ou `tar -tzf` : contenu d'une archive, sans extraire.
- `file` : nature réelle d'un fichier.
- `diff -r A B` : compare deux dossiers. **Aucune sortie** signifie qu'ils sont identiques.

### 3.7 Pièges déjà rencontrés

| Piège | Conséquence |
|---|---|
| `-czfv` | `-f` prend `v` comme nom d'archive |
| Même nom pour l'archive et la source | Erreur « Is a directory » |
| Archive créée **dans** le dossier qu'on archive | `tar` refuse de s'inclure lui-même, ou crée une boucle |
| Créer une archive sans `-z` mais la nommer `.tar.gz` | Extension trompeuse |
| Réutiliser un nom d'archive existant | `tar` **écrase sans prévenir** |
| Extraire sur place, dans un dossier non vide | Les fichiers existants sont **écrasés** |
| `gzip` sans `-k` | L'original disparaît |
| `.tar.gzip`, `.tar.gz.tar` | Extensions non standard |

---

## 4. Niveau 0 — Mise en place

Crée `~/lab-linux/atelier-archives` et, dedans, l'arborescence suivante avec **tes propres commandes** :

```
projet-demo/
├── src/
│   ├── app.py
│   └── config.txt
├── docs/
│   ├── notes.md
│   └── guide.md
├── logs/
│   ├── serveur.log
│   └── etc.txt
└── data/
    └── nombres.txt
```

Contenus à produire avec `echo`, les redirections et les tubes :

- `app.py` : fichier vide.
- `config.txt` : 3 lignes de la forme `cle=valeur`.
- `notes.md` et `guide.md` : 2 lignes chacun.
- `serveur.log` : au moins 6 lignes qui mélangent `INFO`, `WARN` et `ERROR`.
- `etc.txt` : la liste **détaillée et récursive** de `/etc`, redirigée dans ce fichier. Les messages d'erreur (droits refusés) doivent être **jetés** et non écrits dans le fichier.
- `nombres.txt` : les nombres de 1 à 50000, un par ligne. Lis `man seq`.

Vérifie avec `ls -R projet-demo` puis `ls -lh` sur chaque dossier. Note la taille de `nombres.txt` et de `etc.txt`.

---

## 5. Niveau 1 — Application directe (6 points)

Dans `atelier-archives`, en **un point par exercice** :

**1.1** Crée une archive **non compressée** `demo.tar` de `projet-demo`. Affiche sa taille.

**1.2** Crée une archive **compressée** `demo.tar.gz` de `projet-demo`. Compare les tailles de `demo.tar` et `demo.tar.gz` avec `ls -lh`. *Écris :* pourquoi l'une est plus petite, et quel fichier du projet explique l'essentiel de la différence ?

**1.3** **Liste** le contenu de `demo.tar.gz` sans extraire. Compte le nombre d'entrées avec un **tube**.

**1.4** Crée `restaure-1` (vide), extrais `demo.tar.gz` **dedans** avec `-C`, puis compare avec l'original à l'aide de `diff -r`. *Écris :* que signifie l'absence de sortie ?

**1.5** Copie `data/nombres.txt` en `copie.txt`. Compresse `copie.txt` avec `gzip` **sans option**. *Écris :* qu'est-il arrivé à `copie.txt` ? Récupère-le ensuite avec la commande de décompression.

**1.6** Recommence avec `gzip` en **conservant l'original**. Affiche le taux de compression avec `gzip -l`. *Écris :* quel est ce taux, et pourquoi `nombres.txt` se compresse-t-il aussi bien ?

---

## 6. Niveau 2 — Réflexion et diagnostic (4 points) 🔮

Pour chacun : **prédiction écrite avant**, exécution dans `atelier-archives`, comparaison, explication.

**2.1 🔮** Prédis ce que fait `tar -czfv test1 projet-demo`. Quel fichier est créé, avec quel nom, et que contient-il ? Vérifie avec `ls`, `file` et `tar -t`, puis supprime le fichier fautif avec `rm -i`. *Écris :* ce que `-czfv` a fait de travers, en une phrase.

**2.2 🔮** Crée `demo2.tar.gz` avec `tar -cvf demo2.tar.gz projet-demo` (sans `z`). Compare avec `file demo.tar.gz` et `file demo2.tar.gz`. *Écris :* ce que ça te dit sur la fiabilité d'une extension.

**2.3 🔮** Prédis ce qui se passe avec `tar -czvf projet-demo/sauv.tar.gz projet-demo` : message de `tar` et contenu de l'archive. Exécute, vérifie avec `tar -tzf`, puis supprime `projet-demo/sauv.tar.gz` avec `rm -i`. *Écris :* pourquoi ne faut-il pas créer l'archive dans le dossier archivé ?

**2.4 🔮** Dans `restaure-1`, ajoute une ligne à un fichier extrait avec `>>`. **Ré-extrais** l'archive dans le **même** dossier. Prédis ce que devient ta modification, puis vérifie. *Écris :* quel danger cela représente sur un serveur en production ?

---

## 7. Niveau 3 — Exercices combinés (5 points)

**3.1** Crée `docs-logs.tar.gz` contenant **uniquement** `docs/` et `logs/` (pas `data/`, pas `src/`), sans déplacer de fichiers. Vérifie avec `tar -t`.

**3.2** Crée `sans-logs.tar.gz` contenant tout le projet **sauf** les fichiers `.log`. Cherche l'option d'exclusion **dans `man tar`** (recherche avec `/`), puis vérifie avec `tar -t`.

**3.3** Extrais **un seul fichier**, `docs/notes.md`, d'une de tes archives dans un nouveau dossier `restaure-2`, sans extraire le reste. Indice : le nom à donner doit être écrit **exactement** comme dans la liste de `tar -t`.

**3.4** Sans extraire, trouve dans le contenu de `demo.tar.gz` les fichiers dont le nom contient `.md`, puis compte-les. Utilise un tube.

**3.5** *Défi.* Crée une archive nommée automatiquement avec la **date du jour**, de la forme `sauvegarde-AAAA-MM-JJ.tar.gz`. Indices : `man date`, et la forme `$(commande)` qui insère le résultat d'une commande dans une autre.

---

## 8. Niveau 4 — Cas d'étude (5 points)

**Cas A — Sauvegarde et restauration partielle (2 points).**
1. Crée une archive de sauvegarde de `projet-demo`.
2. Écrase **par erreur** `src/config.txt` avec une redirection `>`.
3. Restaure **uniquement ce fichier** depuis l'archive.
4. **Prouve** que le fichier est revenu à l'état d'origine.

*Écris :* pourquoi ne pas ré-extraire toute l'archive sur place ?

**Cas B — Archive reçue d'un inconnu (2 points).**
Tu reçois `livraison.tar.gz`. *Écris* la procédure en 5 étapes que tu suis **avant** de l'extraire, puis **applique-la** à l'une de tes archives. Ta procédure doit justifier : la vérification de la **nature** du fichier, la lecture de son **contenu** (attention aux chemins absolus ou contenant `..`), le choix du **dossier de destination**, et ce que tu contrôles **après** l'extraction.

**Cas C — Choisir le bon outil (1 point).**
Pour chaque situation, indique l'outil et justifie en une phrase :
- a) envoyer un dossier à un collègue sous Windows ;
- b) compresser un seul gros fichier de journal ;
- c) sauvegarder un dossier en conservant droits et propriétaires ;
- d) regrouper des images déjà compressées, sans perdre de temps à les recompresser.

**Bonus (non noté) — zip.** Vérifie avec `type zip unzip`. Si les deux existent : crée `demo.zip`, liste-le, extrais-le dans un dossier vide, puis compare sa taille à celle de `demo.tar.gz`. Sinon, note simplement « reporté en Semaine 4 ».

---

## 9. Évaluation

| Niveau | Points |
|---|---|
| 1 — Application directe | 6 |
| 2 — Réflexion et diagnostic | 4 |
| 3 — Exercices combinés | 5 |
| 4 — Cas d'étude | 5 |
| **Total** | **20** |

- **Seuil de validation : 16/20.**
- Les parties fausses sont **exploitées** : chacune devient un exercice de reprise ciblé.
- **Lien avec la Leçon 4 :** les exercices 1.2, 1.3, 1.4, 1.6 et 2.1 correspondent aux éléments qui manquaient pour la valider. S'ils sont corrects, la Leçon 4 passe le seuil.

---

## 10. Nettoyage final

Une fois l'atelier corrigé, supprime les fichiers de test (`test1`, `demo2.tar.gz`, archives et dossiers `restaure-*`) **en les nommant**, avec `rm -i` ou `rm -ri` après un `ls` sur la cible.

---

## 11. Format d'envoi

Pour chaque exercice :

```
Exercice X.Y
Prédiction : ...   (seulement pour les 🔮)
Commandes : ...
Sortie : ...
Explication : ...
```

---

## 12. English corner

| English | Français |
|---|---|
| archive / tarball | archive |
| to compress / to decompress | compresser / décompresser |
| to extract (to unpack) | extraire |
| to list | lister |
| backup / to restore | sauvegarde / restaurer |
| to exclude | exclure |
| compression ratio | taux de compression |
| lossless | sans perte |
| to overwrite | écraser |
| to verify | vérifier |

*"Always list an archive before you extract it."*
