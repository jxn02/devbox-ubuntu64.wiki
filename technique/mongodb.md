## MONGODB ##

* Utiliser attributes/mongodb.rb pour changer la version de téléchargement ou la clé d’authentification du paquet. Le storage est modifié en wiredTiger à la place de mmapv1 car sinon un bug survient au moment du démarrage du service;

* Il peut arriver que la clé d’authentification ne passe pas, il est donc impossible de récupérer le paquet mongodb-org. Pour y palier, commenter les lignes concernant mongodb dans attributes/default.rb et recipes/default.rb et installer manuellement mongodb dans la VM avec la commande :

  sudo apt-get install --allow-unauthenticated mongodb-org=3.2.0