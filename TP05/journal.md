# Journal TP 05 – Git distant avec GitHub



Nom : Prenellia ONKINKALI  

Dépôt GitHub : https://github.com/prenelliaonkinkali-oss/demo-git-prenellia



## Étape 3 – Vérification du dépôt



J'ai vérifié les remotes avec `git remote -v` et les branches avec `git branch -vv`.



Ma prédiction était de voir `\[origin/main]` à côté de la branche main. C'était bien le cas. Cela signifie que ma branche locale suit la branche main du dépôt distant.



## Étape 4 – Ajout du remote SSH



Comme j'avais cloné le dépôt en HTTPS, j'ai ajouté un deuxième remote en SSH.



J'ai utilisé la commande :



`git remote add ssh-origin git@github.com:prenelliaonkinkali-oss/demo-git-prenellia.git`



Après vérification, j'avais bien les deux remotes : `origin` en HTTPS et `ssh-origin` en SSH.



## Étape 5 – Création du README



J'ai créé le fichier README.md avec le nom du TP et mon nom :



```text

TP 05 - Git distant avec GitHub

Prenellia ONKINKALI

```



J'ai ensuite envoyé le commit sur GitHub.



## Étape 7 – Utilisation de git pull



J'ai modifié le README directement sur GitHub, puis j'ai lancé `git pull` depuis mon ordinateur.



Je pensais que Git ferait un fast-forward. C'est bien ce qui s'est passé. La modification faite sur GitHub a été récupérée sans créer de commit de fusion.



## Étape 8 – Utilisation de git fetch



J'ai fait une deuxième modification directement sur GitHub, puis j'ai lancé `git fetch`.



Je pensais que le nouveau commit apparaîtrait sur `origin/main`, mais pas encore sur ma branche locale `main`. C'était bien le résultat obtenu.



J'ai vérifié avec `git log --oneline --all --graph`.



## Étape 9 – Deuxième clone



J'ai créé un deuxième clone dans le dossier `demo-git-B`.



J'ai utilisé deux dossiers pour représenter deux développeurs :

 A : `demo-git-prenellia`

 B : `demo-git-B`



## Étape 10 – Modification par le développeur A



J'ai ajouté une ligne dans le README et créé le commit X.



Lors du premier push, Git a refusé l'envoi parce que le dépôt distant avait avancé.



J'ai donc utilisé `git pull --rebase origin main`. Un conflit est apparu dans le README. J'ai gardé les deux modifications, puis j'ai continué le rebase.



Le commit obtenu était `65b88b5`. J'ai ensuite réussi à l'envoyer sur GitHub.



## Étape 11 – Récupération par le développeur B



Je suis passée dans le dossier B pour récupérer les modifications avec `git pull`.



Le développeur B a ainsi récupéré le travail du développeur A.



## Étape 12 – Modification du commit avec amend



Depuis le dossier A, j'ai modifié le dernier commit avec :



`git commit --amend -m "docs: modification amendée par le développeur A"`



Le nouveau commit avait l'identifiant `64120b6`.



J'ai essayé de faire un push normal, mais Git l'a refusé avec le message `non-fast-forward`. Cela s'explique par le fait que j'avais modifié un commit déjà présent sur GitHub.



## Étape 13 – Travail du développeur B



Dans le dossier B, j'ai créé le fichier `IDEES.md`, puis j'ai fait un commit et un push.



Le commit B1 avait pour identifiant `d4d682c`. Il a bien été envoyé sur GitHub.



## Étape 14 – Test de force-with-lease



Je suis retournée dans le dossier A et j'ai essayé :



`git push --force-with-lease`



Git a refusé l'envoi avec le message `stale info`.



Je pensais que cela arriverait, car le développeur A n'avait pas encore récupéré la nouvelle modification envoyée par B.



\## Étape 15 – Rebase après récupération



J'ai lancé `git fetch origin`, puis j'ai regardé l'historique avec `git log --oneline --all --graph`.



J'ai ensuite exécuté :



`git rebase origin/main`



Git a indiqué qu'il avait ignoré le commit `64120b6`, car son contenu était déjà présent dans l'historique.



Après vérification, le commit B1 était toujours présent et ma branche main était synchronisée avec origin/main.



\## Étape 16 – Vérification du développeur B



Je suis retournée dans le dossier B et j'ai exécuté `git pull`, puis `git status`.



Git a répondu `Already up to date`. Le dépôt B était également à jour et ne contenait aucun changement en attente.



\## Étape 17 – Création d'une Issue



J'ai créé une Issue sur GitHub avec le titre :



\*\*Améliorer la documentation du projet\*\*



J'ai ajouté une description avec deux points concernant l'amélioration du README et les explications des commandes Git.



J'ai également associé un label et le milestone TP 05.



Lien de l'Issue : https://github.com/prenelliaonkinkali-oss/demo-git-prenellia/issues/1



\## Étape 18 – Fermeture de l'Issue



Pour terminer, j'ai ajouté une ligne dans le README et créé un commit avec le message :



`docs: compléter la documentation - Closes #1`



J'ai ensuite fait un push. Le commit a bien été envoyé sur GitHub.



Le mot-clé `Closes #1` permet de fermer automatiquement l'Issue associée.



Lien du commit : https://github.com/prenelliaonkinkali-oss/demo-git-prenellia/commit/a072bd4



\## Bilan



Ce TP m'a permis de mieux comprendre comment travailler avec GitHub et plusieurs copies d'un même dépôt. J'ai aussi pu voir la différence entre `git fetch` et `git pull`, résoudre un conflit et comprendre pourquoi certains push sont refusés. La partie avec les deux développeurs m'a surtout permis de comprendre l'importance de récupérer les modifications des autres avant de modifier l'historique.

