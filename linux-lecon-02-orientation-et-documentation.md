# Formation Linux et Terminal — Leçon 2
## S'orienter et se documenter dans le terminal (Semaine 1)

---

## 1. Objectifs pédagogiques

À la fin de cette leçon, tu sauras :

- décomposer une commande (commande, options, arguments) ;
- lire la documentation intégrée avec `man` et `help` ;
- réutiliser ton historique sans danger ;
- identifier la machine, l'utilisateur et le système sur lesquels tu travailles.

---

## 2. Théorie

### 2.1 Anatomie d'une commande

```
commande   [options]   [arguments]
ls          -lah        /var/log
```

- La **commande** est le programme à lancer.
- Les **options** modifient son comportement (`-l`, `-a`, ou la forme longue `--all`). `-lah` regroupe trois options : `-l`, `-a`, `-h`.
- Les **arguments** désignent ce sur quoi la commande travaille (un fichier, un dossier).

### 2.2 Deux familles de commandes

- **Externes** : de vrais programmes sur le disque (`ls`, `cp`). Leur documentation est dans `man`.
- **Intégrées au shell** (*builtins*) : codées dans Bash lui-même (`cd`, `history`). Leur aide est dans `help`.

La commande `type` indique la nature d'une commande :

```
$ type cd
cd is a shell builtin
$ type ls
ls is aliased to `ls --color=auto'
```

### 2.3 Les alias

Un **alias** est un raccourci défini dans la configuration du shell (fichier `~/.bashrc`). Ici, `ls` est en réalité un alias de `ls --color=auto`, ce qui explique les couleurs. `type -a ls` montre à la fois l'alias et le vrai programme.

---

## 3. Les commandes

| Commande | Rôle | À retenir |
|---|---|---|
| `clear` | Efface l'écran | Raccourci : `Ctrl+L` |
| `man ls` | Manuel de `ls` | Voir ci-dessous |
| `help cd` | Aide d'une commande intégrée | |
| `ls --help` | Résumé rapide d'une commande externe | |
| `history` | Liste des commandes tapées | `history 10` pour les 10 dernières |
| `whoami` | Utilisateur courant | |
| `hostname` | Nom de la machine | |
| `uname` | Infos sur le système | Voir ci-dessous |

### Naviguer dans une page `man`

| Touche | Effet |
|---|---|
| `/mot` puis Entrée | Cherche `mot` |
| `n` | Occurrence suivante |
| Espace | Page suivante |
| `q` | Quitte |

**Lire une page `man` :** va d'abord à `SYNOPSIS` (la forme de la commande), puis `DESCRIPTION`, puis `OPTIONS`. Ne la lis pas en entier : cherche ce qu'il te faut avec `/`. C'est la compétence qui te rend autonome.

### `uname`

| Commande | Résultat |
|---|---|
| `uname` | Nom du noyau uniquement (« Linux ») |
| `uname -s` | Nom du noyau |
| `uname -r` | Version du noyau |
| `uname -m` | Architecture |
| `uname -a` | Tout |

`uname` donne le **noyau**, pas la **distribution**. Pour la distribution, on lit le fichier `/etc/os-release` avec `cat` (étudié en semaine 2).

### Réutiliser l'historique

- `↑` : commande précédente
- `Ctrl+R` : recherche dans l'historique
- `!!` : relance la dernière commande
- `!42` : relance la commande n° 42 de `history`

---

## 4. Démonstration (illustrative)

```
alice@pc:~$ whoami
alice
alice@pc:~$ hostname
pc
alice@pc:~$ uname -sr
Linux 5.15.90
alice@pc:~$ history 3
  101  pwd
  102  ls -la
  103  history 3
```

---

## 5. Sécurité

- **`!!` et `!n` relancent une commande sans te la remontrer** avant l'exécution. Si la dernière commande était un `rm`, tu la rejoues à l'aveugle. Affiche d'abord avec `history`, relis, puis relance.
- **L'historique est un fichier** (`~/.bash_history`). Un mot de passe tapé dans une commande y reste **en clair**.
- Une erreur n'est pas un échec : le message d'erreur est une information. Lis-le en entier avant de réagir.

---

## 6. Exercices

Écris toujours les commandes **en entier**.

1. Dans `ls -lah /var/log`, identifie la commande, les options et l'argument.
2. Quelle commande ouvre le manuel de `cp` ? Une fois dedans, comment cherches-tu le mot `recursive`, et comment quittes-tu ?
3. Pourquoi utilise-t-on `help cd` plutôt que `man cd` ? Quelle commande te permet de le vérifier ?
4. Écris la commande qui affiche uniquement les 5 dernières entrées de l'historique.
5. Écris la commande qui donne **uniquement la version du noyau**.
6. Pourquoi est-ce dangereux de taper un mot de passe directement dans une commande ? Quel fichier le garde ?

---

## 7. Mise en situation

Tu te connectes à un serveur inconnu et on te demande un rapport en trois lignes : **qui tu es, sur quelle machine tu es, quel système tourne**. Quelles commandes lances-tu, et dans quel ordre ?

---

## 8. Évaluation

Les questions 1 à 6 comptent pour la note. Il faut 5 sur 6 pour atteindre 80 %. La mise en situation est notée à part.

---

## 9. Laboratoire 1 (sur Ubuntu)

Tape chaque commande **en entier** et garde la trace de ce que le terminal répond.

1. Va dans `/var/log` avec un chemin **absolu**, puis vérifie avec `pwd`.
2. Remonte à `/` en une commande, puis redescends dans `/etc/ssh` avec un chemin **absolu**. Vérifie avec `pwd`.
3. Reviens chez toi avec `cd ~`, puis liste **tous** les fichiers, cachés compris, avec le détail (`ls -la`).
4. Ouvre le manuel de `ls`, cherche `human-readable`, puis quitte.
5. Lance `type cd`, `type ls`, `history 5` et `uname -sr`.

---

## 10. Fiche à retenir

- Une commande complète : `commande` + `options` + `arguments`. Écris-la **en entier**.
- `man commande` pour les commandes externes, `help commande` pour les commandes intégrées, `type commande` pour savoir laquelle est laquelle.
- Dans `man` : `/mot` cherche, `n` suivant, `q` quitte.
- `whoami` : qui. `hostname` : où. `uname -a` : quel noyau.
- `!!` relance sans montrer : affiche avant de relancer.
- `~/.bash_history` garde tout en clair : ne tape jamais de mot de passe dans une commande.

### Erreurs fréquentes

- Écrire `man` sans l'argument (`man cp`) ou `mot` au lieu de `/mot` pour chercher.
- Répondre `uname` seul pour un rapport système : il faut `uname -a` ou `uname -sr`.
- Confondre noyau (`uname`) et distribution (`/etc/os-release`).
- Laisser une réponse inachevée : dans un terminal, une commande incomplète donne une erreur, ou un autre résultat que celui attendu.
