# A- Identification du problème
### 1. Problème Apache
* Symptôme 

Lors du lancement du serveur www, une erreur indique qu'aucun Multi-Processing Module (MPM) n'est chargé dans la configuration Apache.
![image](https://github.com/user-attachments/assets/abb700ba-fbf1-4b51-b301-3276a4884129)

* Outils utilisés:
    * apache2ctl configtest : permet de tester la syntaxe de configuration d'Apache.
    * apache2ctl -S : affiche les virtual hosts configurés.
### 2. Problème Postfix
* Symptômes :

Le serveur mail ne fonctionne pas correctement sans une configuration adéquate dans resolv.conf et main.cf.
![image](https://github.com/user-attachments/assets/69a2e1e5-c19b-425b-9965-7342a1490e70)

* Outils utilisés :
cat /etc/passwd : pour vérifier les utilisateurs

postfix start/restart : redémarrage du service.


Tests d'envoi/réception de mails.


# B- Collecte des symptômes
* Outil 1 : 

apache2ctl configtest

Machine : Serveur Apache (www.woodytoys.lab)
Paramètres : Aucun
Output Syntaxe Ok
Déduction : La syntaxe du fichier apache2.conf est correcte.

* Outil 2 :
![image](https://github.com/user-attachments/assets/ed5966aa-c56a-432e-b180-a6225da298e7)

 apache2ctl -S

Machine : Serveur Apache (www.woodytoys.lab)
Paramètres : Aucun
Output 
Déduction : Les virtual hosts n'ont pas été activés.


* Outil 3 : 

cat /etc/passwd

Machine : Serveur mail
Paramètres : Aucun
Output :
ruby
Copier le code


# C- Description du problème 
1. Apache :

Le problème initial était lié au non-chargement du module MPM.
Ensuite, les virtual hosts n'étaient pas activés. Cela empêchait l'accès aux sites web via www.woodytoys.lab et blog.woodytoys.lab.
Postfix :

Une mauvaise configuration dans main.cf bloquait les connexions SMTP.
De plus, le serveur DNS n'était pas correctement défini dans /etc/resolv.conf.
 

# D- Proposition de solution 
ServerName [www.woodytoys.lab](http://www.woodytoys.lab/)
Que faire pour régler le problème? 
Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu. 

# F- Conclusion
Après ces manipulations, les services Apache et Postfix fonctionnent correctement :

Les sites web sont accessibles.
Les utilisateurs peuvent envoyer et recevoir des e-mails.
