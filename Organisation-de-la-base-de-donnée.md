dernière mise à jour : Avril 2020

## Nomenclature

|Dans le code|Dans l'interface|
|------------|----------------|
|`Membership`|Membre (l'entité qui porte l'adhésion ; le numéro de membre ; ...). Peut avoir 1 ou plusieurs bénéficiaires|
|`Beneficiary`|Bénéficiaire|
|`User` (FosUser)|L'utilisateur (e-mail et mot de passe). En règle général rattaché en "one-to-one" à un bénéficiaire|
|`Registration`|Adhésion|
|`Job`|Poste de bénévolat|
|`Shift`|Créneau|
|`Period`|Créneau type (l'ensemble = Semaine type)|
|`PeriodPosition`|Poste (d'un créneau type)|
|`Formation`|Formation|
|`MembershipShiftExemption` & `ShiftExemption`|Exemption de bénévolat|
|`TimeLog`|Logs de temps (qui permettent de calculer le compteur de temps (et d'épargne))|
|`Commission`|Commission|
|`Event` & `EventKind`|Événements|
|`Proxy`|Une procuration pour un événement|
|`Note`|Note|
|`Task`|Tâche|
|`OpeningHour` & `OpeningHourKind`|Horaires d'ouvertures|
|`ClosingException`|Fermeture exceptionnelle|
|`SwipeCard`|Badge|
|`Code`|Code généré pour le boitier à clef|
|`SocialNetwork`|Réseau social|
|`Service`|Service tiers avec connection OAuth|
|`ShiftFreeLog`, `PeriodPositionFreeLog`, `SwipeCardLog`|Logger des actions|

## Diagram de la base de donnée

![image](https://i.ibb.co/FhMN2WM/Carte-BDD-espace-membre.png)

Avril 2020 (à mettre à jour)