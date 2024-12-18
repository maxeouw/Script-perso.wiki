# Utilisation de l'IA lors de la réalisation du script
## Outil principal utilisé
L'outil principal utilisé a été ChatGPT. J'ai choisi cet outil pour son efficacité dans le développement en Python.

## Étapes et mesures d'utilisation
Dans un premier temps, l'outil a été utilisé pour générer des idées concernant le script, car je ne savais pas vraiment par où commencer. J'ai donc posé le prompt suivant :

"Comment devrais-je faire pour réaliser un script qui recevrait des fichiers CSV contenant des informations sur les stocks d'une entreprise, chaque fichier correspondant à une catégorie ou un département, et effectuer les opérations suivantes : consolider ces fichiers en une base unique, rechercher des informations rapidement (par produit, catégorie, prix, etc.) et générer un rapport récapitulatif exportable. Tout cela avec une gestion en ligne de commande interactive. Ne m'envoyez pas de code, uniquement les démarches à suivre."

En suivant les résultats de ce premier prompt, j'ai écrit une première version du code. Pour certaines parties spécifiques, j'ai également sollicité l'IA afin d'obtenir des indications supplémentaires. Une fois cette première version terminée, j'ai réalisé un commit de mon travail.

Ensuite, j'ai demandé à ChatGPT de me citer les bonnes pratiques de programmation en Python et de les appliquer à mon code. Je lui ai ensuite demandé de me generer une série de test unitaires pour le script et ai modifié celui-ci en suivant les erreurs indiquées par les tests.

## Problémes rencontrés

Certains des tests unitaires générés par l'IA n'étaient pas corrects. Nottement des tests concernant le calcul du nombre de colones des fichiers CSV qui affichaient le mauvais nombre de colones.