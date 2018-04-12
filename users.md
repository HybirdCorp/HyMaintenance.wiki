# Utilisateurs
Voici la liste des différents personnes qui peuvent être amené à utiliser *Hymaintenance* ainsi que leurs droits d'utilisation.

* Intervenant *operator*: actuellement, cette personne a tout les droits. Elle peut : 
    * créer des contrats
    * créer des issues
    * ajouter des crédits
    * etc ...
* Manager *manager*: peut consulter la page récapitulative de la société.
* Auteur *Issuer* : c'est l'auteur d'une issue, actuellement c'est uniquement un Salarié (TODO: peut être aussi un Intervenant ou un Manager).

Ne sont pas des utilisateurs mais existe dans l'application :
* Salariés *employee* : ne peut pas se logger

* TODO admin : prendre des droits de l'*operator* tels que *créer les sociétés*.

*Note : dans le model : MaintenanceConsumer(salarié), MaintenanceUser(intervenant/manager)*