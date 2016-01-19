# PERCONA
	
__Percona Server__ est un logiciel gratuit, compatible, amélioré, drop-in open source pour remplacer MySQL® qui fournit une performance supérieure, l'évolutivité et l'instrumentation.

_Plus d'info sur le site de [Percona](https://www.percona.com/)._

## <u>Configuration
Afin de configurer les bases de données de la VM, il faut choisir le/les nom(s) des BDDs à créer,  dans le fichier **"config.yml"**.

Ce fichier se trouve à la racine de la box, ensuite il faut saisir :

- BDD(s) : Pour créer plusieurs BDD, saisir comme ceci : 
```
 dbname:
	-'magento1'
	-'magento2'
username	
```
### *Attributes*
Dans l'arborescence suivante :

> cookbooks/devbox/attributes/percona.rb

Ici configuration pour récupérer les valeurs des variables du fichiers de configuration : 
> require 'yaml'
params = YAML::load_file("/vagrant/config.yml")

Paramètre pour changer le nom d'utilisateur de base de Percona :
>default["percona"]["server"]["debian_username"] = "root"

Paramètre pour supprimer le mot de passe sur l'utilisateur Root :
>default["percona"]["skip_passwords"] = "true"

Récupération des variables depuis le fichier __"config.yml"__
>default["database"]["dbname"] = params['mysql']['dbname']
>default["database"]["username"] = params['mysql']['username']
>default["database"]["password"] = params['mysql']['password']

### *Recipes*

On inclus les _"Recipes"_ de base du cookbook de Percona
```
include_recipe 'percona::default'
include_recipe 'percona::server'
```
Ensuite on crée des templates afin de créer automatiquement les BDDs et l'utilisateur

```  
template '/etc/mysql/create_db.sql' do
source 'percona/create_db.sql.erb'
mode '0755'
owner node['devbox']['user']
group node['devbox']['group']
variables({
:database_name => node["database"]["dbname"]
 })
end

execute "mysql-create-db" do
   command "/usr/bin/mysql < /etc/mysql/create_db.sql"
 end

template '/etc/mysql/create_user.sql' do
source 'percona/create_user.sql.erb'
mode '0755'
owner node['devbox']['user']
group node['devbox']['group']
 variables({
    :username => node["database"]["username"],
    :password => node["database"]["password"]
 })
end

execute "mysql-create-user" do
 command "/usr/bin/mysql < /etc/mysql/create_user.sql"
end
```
### *Templates*
##### Création des BDDs : 
```
<% if (node["database"]["dbname"]) %>
    <% @database_name.each do |db| -%>
     CREATE DATABASE IF NOT EXISTS <%= db %>;
    <% end -%>
<% end -%>
```
##### Création de l'utilisateur : 
``` 
GRANT ALL PRIVILEGES ON *.* TO '<%= @username %>'@'localhost';
FLUSH PRIVILEGES;
```
###Connexion
Pour se connecter à la base de données en root : 

> mysql -u root;

Si l'on souhaite se connecter via l'utilisateur défini dans le __"config.yml"__ : 

>mysql -u (nom_utilisateur);

```
#!python

def wiki_rocks(text):
    formatter = lambda t: "funky"+t
    return formatter(text)
```

```
#!ruby
define('test', TEST);
```
