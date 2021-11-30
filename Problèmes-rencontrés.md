# Partie Controller REST
## IllegalStateException with Failed To Load ApplicationContext
- Origine  
Mauvaise synchronisation du build.gradle
- Résolution  
Synchroniser le fichier avec les implémentations à l'aide de l’icône de synchronisation gradle en haut à droite.
- Source  
https://stackoverflow.com/questions/17220432/failed-to-load-applicationcontext-for-junit-test-of-spring-controller
## Failed to determine a suitable driver class
- Origine  
Impossibilité de créer un conteneur Docker à l'aide d'un script.
- Résolution  
Créer manuellement le conteneur Docker avec Postgres.
- Source  
https://stackoverflow.com/questions/51403991/springboot-postgres-failed-to-determine-a-suitable-driver-class
# Partie Controller Persistence
## NullPointerException
- Origine  
Il manque un paramètre pour le remplissage de la base de données.
- Résolution  
Ajouter le paramètre manquant (ici, l'ID).
- Source  
Tricarico Gianni
# Partie déploiement Heroku
## Build Failed
- Origine
Une classe s'est auto générer
- Résolution
Supprimer la classe auto générer
- Source
Code de monsieur tricarico