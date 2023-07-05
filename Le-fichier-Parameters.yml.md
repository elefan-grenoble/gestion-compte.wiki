### Les paramètres du fichier parameters.yml
L'application Gestion des Comptes 

Le comportement de l'application peut varier en fonction des paramètres choisis par l'épicerie.

|Paramètre|Détail|Exemple de valeur|
|---|---|---|
|`due_duration_by_cycle`|Le nombre d'heures de bénévolat nécessaires par cycle|`180` (3h)|
|`max_time_at_end_of_shift`|à compléter||
|`use_card_reader_to_validate_shifts`|Les créneaux sont-ils validés par une badgeuse (ou similaire) ? Si `true`, un créneau est considéré comme validé si il a bien été effectué|`true` `false`|
|`use_time_log_saving`|La possibilité de mettre du "temps" de côté (épargne). Voir l'issue [#684](https://github.com/elefan-grenoble/gestion-compte/issues/684)|`true` `false`|



|Groupe|Paramètre|Description |Exemple de valeur |Note |
|---|---|---|---|---|			
|Database||||
||`database_host`|Serveur de bases de données|database|	|
||`database_port`|Port du serveur de bases de données	|	3306	||
||`database_name`|Nom de la base de données	|	 symfony||
||` database_user`|Utilisateur de la base de données|	 root	|	|
||`database_password`|Mot de passe de l'utilisateur| 	 secret	| 	|
|Database path||||
  				
||#database_path`| |'%kernel.project_dir%/var/data/data.sqlite'|	A compléter si utilisation de pdo_sqlite	|