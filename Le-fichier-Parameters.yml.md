### Les paramètres du fichier parameters.yml
L'application Gestion des Comptes 

Le comportement de l'application peut varier en fonction des paramètres choisis par l'épicerie.

|Paramètre|Détail|Exemple de valeur|
|---|---|---|
|`due_duration_by_cycle`|Le nombre d'heures de bénévolat nécessaires par cycle|`180` (3h)|
|`max_time_at_end_of_shift`|à compléter||
|`use_card_reader_to_validate_shifts`|Les créneaux sont-ils validés par une badgeuse (ou similaire) ? Si `true`, un créneau est considéré comme validé si il a bien été effectué|`true` `false`|
|`use_time_log_saving`|La possibilité de mettre du "temps" de côté (épargne). Voir l'issue [#684](https://github.com/elefan-grenoble/gestion-compte/issues/684)|`true` `false`|



		
**Database**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|	
|`database_host`|Serveur de bases de données|`database`|	|
|`database_port`|Port du serveur de bases de données	|`3306`||
|`database_name`|Nom de la base de données	|`symfony`||
|` database_user`|Utilisateur de la base de données|`root`||
|`database_password`|Mot de passe de l'utilisateur|`secret`||
|**Database path**|A ajouter si utilisation de pdo_sqlite|`'%kernel.project_dir%/var/data/data.sqlite'`||				

**Application**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|	
|`super_admin.username`|ID du super administrateur|`admin`|| 	
|`super_admin.initial_password`|Mot de passe du super administrateur|`password`||

**Email**			
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|	
|`mailer_transport`|protocole utilisé pour transférer les messages électroniques|`smtp`||
|`mailer_host`|Adresse du serveur d'emails|`mailcatcher`||
|`mailer_port`|Port du serveur d'emails|`1025`||
|`mailer_user`|ID de l'expediteur des emails|`~`||
|`mailer_password`|Mot de passe de l'expéditeur|`~`||
|`mailer_encryption`|Encryption|`null`||

**Transactionnel (#mail user used for transactional) **
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`transactional_mailer_user`|l'utilisateur de l'email transactionnel|`'contact@yourcoop.local'`||
|`transactional_mailer_user_name`|Nom à afficher de l'email transactionnel|`'espace membre'`||

**Domaine de messagerie (base domain used for mail addresses)**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`emails.base_domain`|Nom du domaine du serveur de messagerie|`yourcoop.local`||

**Noms et adresses des différents fonctions émettrices de messages**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---| 
|`emails.contact`|email de contact|||
|`   from_name	`||`'Contact Localcoop'	`||
|`   address`||`contact@yourcoop.local	`||
|`emails.member	`|email pour les membres|||
|`   from_name	`||`'Membres Localcoop'	`||
|`   address	`||`membres@yourcoop.local`||
|`emails.shift	`|emails pour les créneaux|||
|`   from_name	`||`'Créneaux Localcoop'`||
|`   address	`||`creneaux@yourcoop.local`||
|`emails.formation	`|email pour les formations|||
|`   from_name	`||`'Formation Localcoop'`||
|`   address	`||`formations@yourcoop.local	`||
|`   emails.admin`|email pour l'administration|||
|`   from_name	`||`'Admin Localcoop'	`||
|`   address	`||`admin@yourcoop.local`||
|`emails.noreply`|emails automatique |||
|`   from_name`||`'Ne pas répondre'`||
|`   address`||`noreply@yourcoop.local	`||

** Emails utilisables dans des formulaires (# Available emails in some mailing forms)**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`emails.sendable|Variables d'adresses mail utilisables dans des formulaires|||
|||`"%emails.contact%"	`|		|
|||`"%emails.member%"	`|		|
|||`"%emails.shift%"	`|		|
|||`"%emails.formation%"	`|		|
|||`"%emails.admin%"	`|		|
|||`"%emails.noreply%"	`|		|
|`shift_mailer_user	`|?????	|`	 ~	`|		|

** Clé de sécurité (# A secret key that's used to generate certain security-related tokens)**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`secret`|	A quoi ca sert ?	|`ThisTokenIsNotSoSecretChangeIt`|		|

**Routage (#router https://symfony.com/doc/3.4/console/request_context.html)**

The Routing component maps an HTTP request to a set of configuration variables.	
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`router.request_context.host	`|URL de l'application Gestion-Compte	|`membres.yourcoop.local	`|		|
|`router.request_context.scheme	`|Format d'adressage 	|`https / http	`|https / http	|
|`router.request_context.base_url	`|	?	|`		`|		|

**Marque (# Branding)**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`site_name	`|Nom du site (s'affiche dans des  textes de la page d'accueil)	|`Espace membre @ MyLocalCoop	`|		|
|`project_name	`|Nom du projet (s'affiche dans le badeau supérieur)	|`My Local Coop	`|		|
|`project_url	`|URL du projet (lien dans le footer) 	|`https : //yourcoop.local/	`|		|
|`project_url_display	`|Nom du projet (s'affiche dans le footer)	|`yourcoop.local	`|		|
|`main_color	`|Couleur des bandeaux	|`	 #51CAE9	`|code hexa	|
|`local_currency_name	`|Nom de la monaie locale 	|`'monnaie locale'	`|euro, dollard	|


**Contrôle de l'adresse IP (# Whether to enable IP check of the spot)**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`enable_place_local_ip_address_check	`|		|`	 true / false	`|		|
|`	    place_local_ip_address	`|	permet de restreindre l'accès à certaines pages (inscription d'un adhérent par exemple) en fonction de l'IP du client.	|`'127.0.0.1,192.168.0.x'	`||

**Clé du Wiki **
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`wiki_keys_url	`|		|`	 ~	`|		|

**Adhésion (# Registration) **
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`registration_duration	`|Durée de l'adhésion 	|`	 '1 year'	`|	année	|
|`registration_every_civil_year	`|L'adhésion doit-elle être renouvellé à chaque nouvelle année civile ?	|`	 false	`|	true / false	|

**Inscription via Helloasso**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`helloasso_registration_campaign_url	`|URL de la campagne d'adhésions HelloAsso	|`http://www.helloasso.com/associations/my-local-coop/adhesions/re-adhesion`|		|
|`helloasso_campaign_id	`|ID  de la campagne d'adhésions HelloAsso	|`		`|		|
|`helloasso_api_key	`|Clé de la campagne d'adhésions HelloAsso	|`		`|		|
|`helloasso_api_password	`|	Mot de passe de la campgne d'adhésions HelloAsso	|`		`|		|
|`helloasso_api_base_url	`|	Version des API HelloAsso	|`https://api.helloasso.com/v3/	`|		|

**Créneaux (# Shifting configuration)**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`due_duration_by_cycle	`|Le nombre d'heures de bénévolat nécessaires par cycle	|`180	`|	en minutes	|
|`min_shift_duration	`|Durée minimale d'un créneau à réaliser dans un cycle	 	|`90	`|	en minutes	|
|`cycle_duration	`|Durée d'un cycle 	|`'28 days'	`|	en jours	|
|`cycle_type   		`|	Type de cycle 	|`'abcd'	`|'abcd' / null |

**Membres**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`maximum_nb_of_beneficiaries_in_membership	`|Nombre maximal de bénéficiaires par membre	|`2	`|nombre	|
|`new_users_start_as_beginner	`|Pour s'inscrire seul à un créneau, les nouveaux membres doivent avoir fait au moins un créneau (I;e. être inscrit par un admin)	|`	 true	`|	true / false	|
|`allow_extra_shifts	`|Permettre de faire des créneaux supplémentaires dans un cycle 	|` true	`|true / false	|
|`max_time_in_advance_to_book_extra_shifts`|Nombre de jours max pour réserver un créneau supplémentaire	|` '3 days'	`|en jours	|
|`display_gauge	`|Affichage de la jaude sur la page d'accueil 	|`true	`|	true / false	|
|`time_after_which_members_are_late_with_shifts	`|Retard maximal accepté au-delà duquel l'accès à l'épicerie n'est plus autorisée	|`-9	`|	en heure	|
|`reserve_new_shift_to_prior_shifter	`|Pré-réservation du nouveau créneau 	|`	 true	`|	true / false	|
|`forbid_shift_overlap_time	`|		|`	30	`|	en minutes	|
|`max_time_at_end_of_shift	`|		|`	0	`|	en minutes	|
|`forbid_own_shift_book_admin	`|	Restreindre ce que l'admin peut faire sur ses propres crnéeaux	|`	 false	`|	true / false	|
|`forbid_own_shift_free_admin	`|	Restreindre ce que l'admin peut faire sur ses propres crnéeaux	|`	 false	`|	true / false	|
|`forbid_own_shift_validate_admin`|	Restreindre ce que l'admin peut faire sur ses propres crnéeaux	|`	 false	`|	true / false	|
|`forbid_own_timelog_new_admin`|	Restreindre ce que l'admin peut faire sur ses propres crnéeaux	|`	 false	`|	true / false	|
|`display_name_shifters	`|Affichage du prénom et l'initiale du nom des équipiers dans le planning	|`	 false	`|	true / false	|
|`max_nb_of_past_cycles_to_display	`|	Nombre maximal de créneaux passés à afficher 	|`	3	`|	nombre	|
|`use_fly_and_fixed	`|	Permettre aux utilisateurs de s'inscrire sur des créneaux fixes (i.e.   Le m^me jour de la même semaine du cycle)	|`	 false	`|		|


**Evenements (# Events)**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`max_event_proxy_per_member	`|	permet de configurer le nombre maximal de procurations qu'un membre peut porter 	|`	1	`|	nombre	|

**Configuration du profil (# Profile configuration)**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`profile_display_task_list	`|pour cacher le bouton "Tâches en cours" du profil des membres.	|`	 true	`|	true / false	|
|`profile_display_time_log	`|pour permettre d afficher (ou pas) le compteur de temps dans le profil des membres et permettre à chaque membre de consulter sa propre log	|`true	`|	true / false	|

**Configuration d'un utilisateur (# User configuration)
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`user_account_not_enabled_material_icon`|Icone utilisée pour les comptes pas encore activés|`	 'phonelink_off'`|		|
|`user_account_enabled_icon`|Icone utilisée pour les comptes activés	|`	 '☑'	`|		|
|`user_account_enabled_material_icon	`|Icone utilisée pour les comptes ???	|`	 'devices'	`|		|

**Configuration de l'affichage **
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
||	Configuration de l'affichage d'un membre 	|||
|`	    member_withdrawn_icon	`|		|`	 '∅'	`|		|
|`	    member_withdrawn_material_icon	`|		|`	 'block'	`|		|
|`	    member_withdrawn_background_color	`|		|`	 rgba(255, 50, 0, 0.2)	`|		|
|`	    member_frozen_icon	`|		|`	 '❄️'	`|		|
|`	    member_frozen_material_icon	`|		|`	 'ac_unit'	`|		|
|`	    member_frozen_background_color	`|		|`	 rgba(0, 138, 255, 0.1)	`|		|
|`	    member_exempted_icon	`|		|`	 '☂'	`|		|
|`	    member_exempted_material_icon	`|		|`	 'beach_access'	`|		|
|`	    member_exempted_background_color	`|		|`	 rgb(0, 150, 136, 0.1)	`|		|
|`	    member_registration_missing_icon	`|		|`	 '$'	`|		|
|`	    member_registration_missing_material_icon	`|		|`	 'attach_money'	`|		|
|`	    member_registration_missing_background_color	`|		|`	 rgb(0, 150, 136, 0.1)	`|		|
||Configuration pour l'affichage d'un bénéficiaire (# Beneficiary configuration)||
|`	    beneficiary_main_icon	`|		|`	 '⚐'	`|		|
|`	    beneficiary_new_icon	`|		|`	 '★'	`|		|
|`	    beneficiary_flying_icon	`|		|`	 '✈'	`|		|

**Configuration de la badgeuse (# Swipe card configuration)
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`swipe_card_logging	`|	Mise en place du scan du badge à l'entrée de l'épicerie	|`	 true	`|	true / false	|
|`swipe_card_logging_anonymous	`|	Permet de garder un historique de chaque passage de badge 	|`	 true	`|	true / false	|
|`display_swipe_cards_settings	`|	Permet au membre de consulter son historique 	|`	 true	`|	true / false	|
|`use_card_reader_to_validate_shifts	`|l'épicerie valide les créneaux effectuées par le membre (via la badgeuse ou l'administrateur). Les créneaux sont-ils validés par une badgeuse (ou similaire) ? Si true, un créneau est considéré comme validé si il a bien été effectué 	|`	 false	`|	true / false	|

**Configuration des créneaux** 
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
||	    # Fly and fixed	
|`	    fly_and_fixed_allow_fixed_shift_free	`|		|`	 false	`|		|

**Compte epargne temps (# Time log saving)**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`use_time_log_saving	`|	La possibilité de mettre du "temps" de côté (épargne). Voir l'issue [#684](https://github.com/elefan-grenoble/gestion-compte/issues/684)	|`	 false	`|	true / false	|

|`time_log_saving_shift_free_min_time_in_advance_days	`|		|`	 null	`|	jours	|


**Mattermost : messagerie instantanée**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`logging.mattermost.enabled	`|		|`false	`|		|
|`logging.mattermost.level	`|		|`'critical'	`|		|
|`logging.mattermost.url	`|		|`'http://mattermost.yourcoop.local'	`|		|
|`logging.mattermost.channel	`|		|`	 ~	`|		|

**Swiftmailer (Plugin Symfony d'envoi de mail)**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`logging.swiftmailer.enabled	`|		|`	 false	`|	true /false	|
|`logging.swiftmailer.level	`|		|`	 'critical'	`|		|
|`logging.swiftmailer.recipient	`|		|`	 ~	`|		|

**# Divers**
|Paramètre|Détail |Exemple de valeur |Note |
|---|---|---|---|
|`code_generation_enabled	`|		|`	 true	`|		|
|`display_freeze_account	`|	 pour autoriser les membres à geler eux-même leur compte	|`	 true	`|	true / false	|
|`display_freeze_account_false_message	`|	Message affiché quand le gel du compte n'est pas autorisé	|`	 "Le gel de compte n'est pas autorisé."	`|	texte	|

**Boite à clé (# Key Shop)
|`	    display_keys_shop	`|Si l'épicerie utilise la boite à clé 	|`	 true	`|	true / false	|			












































































