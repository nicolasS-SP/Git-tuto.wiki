### Créer un compte Github.com

### Télécharger et installer Sourcetree
Téléchargez Sourcetree: https://www.sourcetreeapp.com/ et lancez l'installation  
Durant l'installation choisissez d'installer la version avec git inclus.  

### Cloner le repo
Cloner le repo télécharge son contenu sur votre pc afin que vous puissiez y faire vos modifications.  
Utilisez le bouton "clone / new" en haut à gauche de Sourcetree.  
En principe on clone la branche "master" qui représente en général le code en production (ou voué à être en production).  

### Flow
Pour modifier le repo suivez ces étapes :  
* Créer une nouvelle branche (bouton "Branch" sur Sourcetree) avec un nom correspondant aux modifications qui vont être apportées
* Faire ses modifications en faisant des "commit" au fur et à mesure
* "checkout" sur la branche "master" (se déplacer sur la branche "master" en clicquant dessus dans la liste des branches)
* "pull" la branche "master" (mettre à jour la branche "master" avec le bouton "Pull")
* "merge" la branche (cliquer sur le bouton "merge" et sélectionner dans le graph le dernier commit fait dans votre branche)
	- Si un message d'erreur vous indique qu'il y a un conflit entre votre merge et la branche master, créer un nouveau commit qui va résoudre le conflit
	- en haut du graph dans la partie "uncommited changes" se trouve la liste des fichirs en conflit, un clic droit sur ces fichiers puis "resolve conflict" permet de choisir si vous voulez résoudre le conflit en prenant votre version ou la version déjà existante sur le repo ("resolve using" + "mine" ou + "their")
	- une fois tout les conflits résolus, appuyez sur le bouton commit, un log indiquant la résolution des conflit est généré automatiquement
* Push sur la branche "master"
* Supprimer la branche (clic droit sur la branche dans la liste des branches puis "Delete branch")

### Commit
Pour que les modifications apportées puissent être envoyées sur le serveur du repo il faut tout d'abord les "commit". C'est à dire indiquer à git les fichiers qui seront envoyées (dans notre cas) lors du "pull request".  
Pour pouvoir "commit" une modification d'un fichier, il faut tout d'abord que ce fichier soit "staged" par git (c'est à dire indiquer à git quels sont les fichiers dont il faut récupérer les modifications).  
Les fichiers "staged" et "unstaged" qui ont été modifié depuis le dernier "commit" sont disponible sur Sourcetree dans le graph dans "Uncommited changes" ou dans "File Status" / "Working Copy".  
Un clic sur un fichier vous permet de voir un "diff" entre votre fichier en local et le fichier dans le dernier "commit" (Git compare les fichiers lignes par lignes).  

Pour pouvoir "commit", il suffit de cliquer sur le bouton "Commit" en haut à gauche.  
Il est très fortement conseillé d'indiquer une description à chacun de vos "commit".  
Faire des "commit" réguliers permet d'avoir un historique de ses modifications et facilite la résolution de conflits.  
Un "commit" peut être annulé en faisant un "revert" (un "revert" est en fait un nouveau "commit" qui annule les modifications, il est donc possible de "revert" un "revert" en cas de "revert" non voulu).  
