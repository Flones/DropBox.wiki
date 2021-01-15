## Liste des routes de l'api DropBoite

La liste complète des routes disponibles est consultable sur le code dans le dossier **routes**

### Gestion de l'utilisateur

  * `/user/incription` : Ajoute un utilisateur en lisant les informations suivantes : 
    * _username_* : nom d'utilisateur du nouveau compte
    * _email_* : email du nouvel utilisateur (voir [syntaxe](https://github.com/Flones/DropBox/wiki/Syntaxe))
    * _password_* : mot de passe de l'utilisateur (doit respecter certains critères de [syntaxe](https://github.com/Flones/DropBox/wiki/Syntaxe) et sera crypté avant d'être stocké)
    * _role_ : détermine le rôle de l'utilisateur Admin ou User(par défaut)

  * `/user/connexion` : Connecte un utilisateur en lisant les informations fournis : 
    * _email_*
    * _password_**

  * `/user/forgot` : Envoie un email à l'utilisateur qui a oublié son mot de passe, ce lien permet la réinitialisation du mot de passe : 
    * _email_*

  * `/user/reset` : Modifie le mot de passe d'un utilisateur
    * _email_*


### Gestion des fichiers

  * `/file/upload` : Ajoute un utilisateur en lisant les informations suivantes : 
    * _username_* : nom d'utilisateur du nouveau compte
    * _email_* : email du nouvel utilisateur (voir [syntaxe](https://github.com/Flones/DropBox/wiki/Syntaxe))
    * _role_ : détermine le rôle de l'utilisateur Admin ou User(par défaut)

  * `/file/edit` : Edite le fichier et enregistre la nouvel version dans la base de données : 
    * _email_*
    * _password_**

  * `/file/delete` : Supprime un fichier de la base de données : 
    * _email_*

  * `/file/list` : Recupere les fichiers du dropbox
    * _email_*


_*information obligatoire_