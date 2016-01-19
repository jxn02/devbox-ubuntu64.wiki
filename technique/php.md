# PHP
## Cookbook

Le cookbook chef utilisé est "php"
URL : [https://supermarket.chef.io/cookbooks/php](https://supermarket.chef.io/cookbooks/php)

Actuellement il s'agit de la version : **1.7.2**

## Implémentation

Pour implémenter le cookbook, une dépendance 'php' a été dans le fichier metadata.rb du cookbook devbox
Ensuite le récipe "devbox/recipes/php.rb" est inclus dans le récipe par défaut de la devbox (devbox/recipes/default.rb)

Le récipe devbox/php est découpé comme suit : 

### Installation Packages / Sources
- Inclusion du récipe par défaut du cookbook PHP

- Installation par package ou sources

- Si package :
    - Installation complémentaire des packages mcrypt, curl, gd, mysql

- Si source :
    - A définir....
    
### Installation XDEBUG

L'installation de XDebug s'effectue par le cookbook "xdebug"
Actuellement il s'agit de la version **1.0.0**

Les directives suivantes sont ajoutées pour accéder au Xdebug depuis IDE :
- remote_enable = 1
- remote_host = "ip de la machine host"

### Installation PHPMessDetector

L'installation de XDebug s'effectue par le cookbook "phpmd"
Actuellement il s'agit de la version **0.0.6**

### Installation PHPCodeSniffer

L'installation de XDebug s'effectue par le cookbook "phpcs"
Actuellement il s'agit de la version **1.1.1**

La dernière version des standards magento 1 est téléchargée depuis le git : git://github.com/magento-ecg/coding-standard.git

### Création du pool de service PHP-FPM

Le pool porte le nom de l'application via la variable project->name (config.yml)
Le poll est lancé via l'utilisateur et groupe défini par les variables user->name et user->group (config.yml)