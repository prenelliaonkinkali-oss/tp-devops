Retour d'expérience  TP06
 Reprendre un dépôt et livrer une version

Nom : Chekina Fossie  
Binôme :Prenellia Onkinkali  
Projet :Inventaire Legacy  
Version préparée :v1.0.0

 1. Travail réalisé

Durant ce TP, j'ai repris un dépôt Git existant afin de l'analyser, de l'améliorer et de préparer une livraison.

J'ai commencé par examiner les fichiers et l'historique du projet. J'ai ensuite nettoyé l'historique avec BFG Repo-Cleaner, notamment pour supprimer les fichiers sensibles et temporaires.

J'ai amélioré le code Java dans `Panier.java` et `Stock.java`, en ajoutant des contrôles sur les prix, les quantités et le calcul de la TVA. J'ai également compilé le projet et exécuté les tests pour vérifier son fonctionnement.

J'ai créé et complété plusieurs documents : README, AUDIT, CONTRIBUTING, LICENSE, CHANGELOG, `.gitignore`, `.env.example` et le journal de suivi.

J'ai aussi travaillé avec des branches Git, des Pull Requests et les revues de ma binôme, Prenellia Onkinkali, qui a examiné et approuvé mes modifications. Enfin, j'ai préparé la version `v1.0.0` avec un tag annoté.

2. Difficultés rencontrées

J'ai rencontré plusieurs difficultés pendant le TP :

- **Gestion des dépôts :** j'ai parfois confondu le dépôt `Devops` avec le dépôt source `inventaire-legacy`. J'ai appris à mieux identifier le dossier de travail avant d'exécuter les commandes.
- **Journal introuvable :** Git ne trouvait pas `journal.md`, car le fichier n'existait pas dans le dépôt où je travaillais. J'ai créé un journal spécifique dans le bon dépôt.
- **Conflit Git :** les branches `arrondi` et `nouvelle-tva` modifiaient la même méthode. J'ai résolu le conflit en conservant le taux de TVA de 5,5 % et l'arrondi à deux décimales.
- **Installation de git-filter-repo :** Git Bash ne reconnaissait pas la commande. J'ai installé l'outil avec Python et utilisé `py -m git_filter_repo` pour effectuer le nettoyage.
- **Publication :** j'ai compris qu'un tag créé localement n'est pas automatiquement publié sur GitHub.

 3. Compétences acquises

Ce TP m'a permis de progresser dans :
- L'utilisation de Git et GitHub.
- La gestion des branches et des Pull Requests.
- La résolution des conflits.
- Le nettoyage et la sécurisation de l'historique.
- La compilation et les tests Java.
- La documentation et le versionnement d'un projet.
- Le travail collaboratif et les revues de code.

 4. Améliorations possibles

Pour améliorer le projet, je pourrais ajouter des tests automatisés avec JUnit, utiliser `BigDecimal` pour les calculs financiers et mettre en place une pipeline GitHub Actions pour automatiser la compilation et les tests.

 5. Bilan personnel

Ce TP m'a permis de mieux comprendre les différentes étapes de la reprise et de la livraison d'un projet. Malgré les difficultés rencontrées, j'ai appris à résoudre des conflits, à nettoyer un historique Git et à mieux organiser mon travail avec GitHub.

Je suis également devenue plus autonome dans l'utilisation des outils de développement et dans la préparation d'une version logicielle.