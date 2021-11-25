# Partie Controller REST
## IllegalStateException with Failed To Load ApplicationContext
- Origine  
Mauvaise synchronisation du build.gradle
- Résolution  
Synchroniser le fichier avec les implémentation à l'aide de l’icône de synchronisation gradle en haut a droite
- Source  
https://stackoverflow.com/questions/17220432/failed-to-load-applicationcontext-for-junit-test-of-spring-controller
## Failed to determine a suitable driver class
- Origine  
Impossibilité de creer un conteneur Docker à l'aide d'un script
- Résolution  
Creer manuellement le conteneur Docker avec Postgress
- Source  
https://stackoverflow.com/questions/51403991/springboot-postgres-failed-to-determine-a-suitable-driver-class
# Partie Controller Persistance
## NullPointerException
- Origine  
Il manque un paramètre pour le remplissage de la base de donnée
- Résolution  
Ajouter le parametre manquant (ici, l'ID)
- Source  
Tricarico Gianni