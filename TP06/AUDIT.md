Audit du dépôt inventaire-legacy



&#x20;1. Présentation



Le dépôt `inventaire-legacy` a été créé avec le script fourni dans le TP.



\- Branche principale : `main`

\- Premier commit : `166ffa8fed3ff2754ef262f60631f578e6993ead`

\- État initial : aucun changement en attente.



&#x20;2. Problèmes trouvés



&#x20;Fichier .env



Le fichier contient une adresse d'API de paiement et une clé API. Il est enregistré dans Git depuis le commit `c27449a`.



Ce fichier ne devrait pas être partagé dans un dépôt. Il faudra le retirer de tout l'historique.



\### Fichier Panier.java



Le taux de TVA est directement écrit dans le code avec la valeur `1.20`.



Il faudrait pouvoir modifier ce taux plus facilement. Le prix ajouté au panier n'est pas non plus vérifié.



\### Fichier Stock.java



Les méthodes `entrer()` et `sortir()` acceptent des nombres négatifs. Cela peut provoquer des erreurs dans le calcul du stock.



La vérification du stock insuffisant est déjà présente.



\## 3. Fichiers à nettoyer



J'ai également trouvé plusieurs fichiers qui ne devraient pas être conservés dans le dépôt :



\- `Panier.java.bak` : copie de sauvegarde identique au fichier original.

\- `target/Panier.class` : fichier compilé.

\- `.depot` : fichier contenant des informations de build.

\- `notes.txt` : contient des notes de travail.



\## 4. Historique Git



Le dépôt contient plusieurs branches : `main`, `arrondi`, `nouvelle-tva` et `test-marc`.



Les branches `arrondi` et `nouvelle-tva` modifient la même méthode dans `Panier.java`.



La première ajoute un arrondi à deux décimales et la deuxième change le taux de TVA à 5,5 %. Il faudra prendre en compte les deux modifications lors de la fusion.



Certains messages de commit ne sont pas assez précis, comme `wip` ou `ça marche ???`.



\## 5. Documentation et tests



Le dépôt ne contient pas de README ni de tests automatisés identifiés.



Il faudra ajouter la documentation et les tests pour faciliter l'utilisation du projet.



\## 6. Corrections à effectuer



Les principales corrections prévues sont :



1\. Retirer `.env` de l'historique Git.

2\. Ajouter `.env` au `.gitignore`.

3\. Créer un fichier `.env.example` sans clé secrète.

4\. Retirer les fichiers temporaires et compilés.

5\. Améliorer les vérifications dans les classes Java.

6\. Ajouter README, CONTRIBUTING et LICENSE.

7\. Préparer les fusions et la version `v1.0.0`.



\## 7. Si le dépôt avait été public



Si le dépôt avait été public, il aurait fallu changer immédiatement la clé API exposée, même après la suppression du fichier. Il aurait aussi fallu vérifier si elle avait été utilisée.

