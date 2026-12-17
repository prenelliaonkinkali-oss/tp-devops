# TP 04 — Maîtriser les fusions

## Étape 1 — Création du dépôt

J'ai créé un nouveau dépôt Git nommé `merge-lab` avec la branche principale `main`.

J'ai créé le fichier `fichier.txt` contenant trois lignes de présentation du projet, puis j'ai effectué le premier commit :

```bash
git init -b main
git add fichier.txt
git commit -m "Initialise le projet"
```

## Étape 2 — Création de la branche feature-a

J'ai créé une branche appelée `feature-a` à partir de `main`.

J'ai ajouté une quatrième ligne dans `fichier.txt`, puis j'ai enregistré cette modification avec un commit.

Commandes utilisées :

```bash
git switch -c feature-a
git add fichier.txt
git commit -m "Ajoute la fonctionnalite A"
```

## Étape 3 — Résultat de la fusion en avance rapide

Avant la fusion de `feature-a` dans `main`, je prévoyais que Git effectuerait une fusion en avance rapide (fast-forward).

Je ne m'attendais donc pas à la création d'un commit de fusion, car la branche `main` n'avait pas évolué depuis la création de `feature-a`.

Ma prédiction était correcte.

Résultat de `git lg` :

```text
* 25a8081 (HEAD -> main, feature-a) Ajoute la fonctionnalite A
* 3f75f93 Initialise le projet
```

## Étape 4 — Pourquoi Git n'a-t-il pas créé de commit de fusion ?

Git n'a pas créé de commit de fusion parce que la branche `main` n'avait pas évolué depuis la création de `feature-a`.

Git a simplement déplacé le pointeur de `main` vers le dernier commit de `feature-a`.

C'est une fusion en avance rapide (fast-forward).

## Étape 5 — Création de branches divergentes

J'ai créé une branche `feature-b` à partir de `main` et ajouté un fichier nommé `feature-b.txt`.

J'ai ensuite effectué un commit sur cette branche.

Pendant ce temps, je suis retournée sur `main`, j'ai créé le fichier `main.txt` et effectué un autre commit.

Les deux branches ont donc évolué séparément.

Commandes principales :

```bash
git switch -c feature-b
git add feature-b.txt
git commit -m "Ajoute la fonctionnalite B"

git switch main
git add main.txt
git commit -m "Ajoute un fichier sur main"
```

## Étape 6 — Fusion avec --no-ff

J'ai utilisé la commande suivante pour forcer la création d'un commit de fusion :

```bash
git merge --no-ff feature-b
```

La commande suivante m'a permis de vérifier le nombre de parents du commit de fusion :

```bash
git cat-file -p HEAD | grep parent
```

Le résultat affiche deux parents.

Le premier parent correspond au commit de la branche `main` et le deuxième au commit de `feature-b`.

La fusion `--no-ff` permet donc de conserver une trace explicite de la fusion dans l'historique.

## Étape 7 — Historique en graphe

Résultat de `git lg` :

```text
*   a8898c2 (HEAD -> main) Merge branch 'feature-b'
|\
| * 23683ee (feature-b) Ajoute la fonctionnalite B
* | 563a927 Ajoute un fichier sur main
|/
* 25a8081 (feature-a) Ajoute la fonctionnalite A
* 3f75f93 Initialise le projet
```

Le graphe montre que les branches `main` et `feature-b` ont évolué séparément avant de se rejoindre dans un commit de fusion.

Ce commit possède deux parents.

Chaque étoile représente un commit et les lignes représentent les différentes branches de travail.

## Étape 8 — Préparation d'un conflit

J'ai créé la branche `feature-c` à partir de `main`.

J'ai modifié la première ligne de `fichier.txt` sur cette branche et effectué un commit.

Je suis ensuite retournée sur `main` et j'ai modifié la même ligne avec un contenu différent.

J'ai enregistré cette modification dans un nouveau commit.

Les deux branches contenaient donc des modifications différentes sur la même ligne du fichier.

## Étape 9 — Conflit de fusion

Lors de la fusion de `feature-c-test` dans `main`, Git a détecté un conflit dans `fichier.txt`.

Message exact affiché par Git :

```text
Auto-merging fichier.txt
CONFLICT (content): Merge conflict in fichier.txt
Automatic merge failed; fix conflicts and then commit the result.
```

Contenu exact de `fichier.txt` pendant le conflit :

```text
<<<<<<< HEAD
Ligne 1 : nouvelle version de main
=======
Ligne 1 : version de la branche feature-c-test
>>>>>>> feature-c-test
Ligne 2 : fonctionnement de Git
Ligne 3 : gestion des branches
Ligne 4 : ajout de la fonctionnalité A
Ligne 1 : version de la branche feature-c
```

Ce conflit est apparu parce que les deux branches avaient modifié la même ligne avec des contenus différents.

## Étape 10 — Résolution manuelle du conflit

J'ai résolu le conflit manuellement dans `fichier.txt` en choisissant une version cohérente de la première ligne et en conservant les autres lignes.

Contenu final du fichier :

```text
Ligne 1 : version finale fusionnée de main et feature-c-test
Ligne 2 : fonctionnement de Git
Ligne 3 : gestion des branches
Ligne 4 : ajout de la fonctionnalité A
Ligne 1 : version de la branche feature-c
```

J'ai ensuite utilisé les commandes suivantes :

```bash
git add fichier.txt
git commit -m "Resout le conflit entre main et feature-c-test"
```

La commande `git add fichier.txt` indique à Git que le conflit est résolu.

La commande `git commit` termine la fusion et