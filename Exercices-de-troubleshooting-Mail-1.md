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

Le serveur mail ne fonctionne pas correctement sans une configuration adéquate dans resolv.conf 
![image](https://github.com/user-attachments/assets/69a2e1e5-c19b-425b-9965-7342a1490e70)

et main.cf.
![image](https://github.com/user-attachments/assets/6b3fd24e-ee7d-47bd-bb99-81137b42c3f1)


* Outils utilisés :
cat /etc/passwd : pour vérifier si les utilisateurs existent

postfix start/restart : redémarrage du service.


Tests d'envoi/réception de mails.


# B- Collecte des symptômes
* Outil 1 : 

    * apache2ctl configtest

    Machine : Serveur Apache (www.woodytoys.lab)


    Output Syntaxe Ok


    Déduction : La syntaxe du fichier apache2.conf est correcte.

* Outil 2 :

 apache2ctl -S

Machine : Serveur Apache (www.woodytoys.lab)


Output 
![image](https://github.com/user-attachments/assets/ed5966aa-c56a-432e-b180-a6225da298e7)


Déduction : Les "virtual hosts" n'ont pas été activés et woodytoys.lab n'est pas défini dans apache2.conf  comme serveur de nom (Servername)

* Outil 3 : 

         cat /etc/passwd
               toto:x:1000:1000:,,,:/home/toto:/bin/bash
               tutu:x:1001:1001:,,,:/home/tutu:/bin/bash

Machine : Serveur mail


Output :  Les utilisateurs toto et tutu existent bien au bon endroit 

Processus de rédaction de mail


Output :
![image](https://github.com/user-attachments/assets/295d0c15-56f8-408a-b3c4-8f42ca67a97d)



# C- Description du problème 
### 1. Apache :

Le problème initial était lié au non-chargement du module MPM.
Ensuite, le manque de la directive indiquant le serveur de nom dans le fichier de /etc/apache2/apache2.conf et les "virtual hosts" non activés. Cela empêchait l'accès aux sites web via www.woodytoys.lab et blog.woodytoys.lab.


### 2. Postfix

Une mauvaise configuration dans main.cf en l'occurrence la définition de la mauvaise adresse  bloquait les connexions SMTP.
      

          # Network from which we accept smtp connexions
          mynetworks = 182.168.0.0/24 127.0.0.0/8 [::1]/128


De plus, le serveur DNS n'était pas correctement défini dans /etc/resolv.conf.
 

# D- Proposition de solution 
### 1. Pour les modules:

          mkdir /etc/apache2/mods-enabled

          a2enmod mpm_prefork
          a2enmod authz_core
          a2enmod dir

### 2. Création des dossiers et fichiers index.html
          # Creation des repertoires de logs
          mkdir -p /var/log/apache2/www
          mkdir -p /var/log/apache2/blog

          mkdir /etc/apache2/sites-enabled

          #Creation des reportoire html
          mkdir -p /var/www/html/www
          mkdir -p /var/www/html/blog
          nano /var/www/html/www/index.html
          <!DOCTYPE html>
          <html>
               <head>
                      <title>Page de Woodytoys</title>
               </head>
              <body>
                      <h1>Bienvenue sur la page de Woodytoys</h1>
              </body>
          </html>


          nano /var/www/html/blog/index.html
          !DOCTYPE html>
          <html>
             <head>
                  <title>Page de Blog</title>
             </head>
             <body>
                  <h1>Bienvenue sur la page de blog</h1>
             </body>
          </html>

### 3. Activation des sites
* a2ensite www-woodytoys-lab
* a2ensite blog-woodytoys-lab


### 4. Ajout des directives 
          
          " ServerName [www.woodytoys.lab](http://www.woodytoys.lab/)" dans etc/apache2/apache2.conf

           Ajouter : nameserver 192.168.0.2 dans /etc/resolv.conf

### 5. Définition de la bonne adresse correspondant au réseau

          # Network from which we accept smtp connexions
          mynetworks = 192.168.0.0/24 127.0.0.0/8 [::1]/128



# F- Conclusion
Après ces manipulations, les services Apache et Postfix fonctionnent correctement :

Les sites web sont accessibles.
Les utilisateurs peuvent envoyer et recevoir des e-mails.
