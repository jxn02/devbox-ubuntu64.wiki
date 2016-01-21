## MAILHOG ##

* Utiliser attributes/mailhog.rb pour changer la version de téléchargement;

* MailHog stocke par défaut les mails dans la RAM, si il redémarre les mails sont perdus. Pour assurer un stockage persistent, on utilise MongoDB. Cela a été changé dans le fichier recipes/mailhog.rb  en réécrivant une partie de la configuration de runit_service et on a ensuite crée un template de lancement personnalisé dans templates/default/sv-mailhog-run.erb dans lequel on passe un paramètre storage pour la commande qui initialise MailHog.

* PHP utilisera le sendmail de MailHog par défaut car on réécrit dans attributes/php.rb le sendmail_path.

* Un virtualhost est en place pour le service. Il est paramétrable dans templates/apache2/sites-available/mailhog.conf.erb
