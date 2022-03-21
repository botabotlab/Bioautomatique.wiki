# Matériel

* Single Board Computer
* Carte SD
* USB to serial adapter 
* Alimentation 5V 2A (micro USB ou type C)
* Ecran, cable HDMI, clavier, souris

#  Linux sur un SBC

## C'est quoi un Single Board Computer ?

[Vidéo de référence](https://youtu.be/Jz3qIB62Gg4?t=12)

## Installation de Linux

[Vidéo de référence](https://youtu.be/AMS-hH0KoLg)

Téléchargement de l'OS
- [Raspberry Pi (Raspi OS)](https://www.raspberrypi.com/software/operating-systems/)
- [Autres SBC (Armbian)](https://www.armbian.com/download/)

Préparation de la carte SD
 - [RaspberryPi imager ](https://www.raspberrypi.com/software/)
 - [Balena Etcher](https://www.balena.io/etcher/)

## Setup du SBC

[Vidéo de référence](https://youtu.be/mAkHGxhrVCg)

[Documentation Raspberry Pi](https://www.raspberrypi.com/documentation)

[Documentation Armbian](https://docs.armbian.com)

# Node-RED

[Documentation de Node-RED](https://nodered.org/docs)

## Installation sur linux (recommandé)

[Guide officiel](https://nodered.org/docs/getting-started/local)

Dependencies 

    $ sudo apt update && sudo apt upgrade -y 
    $ sudo apt install curl -y 
    $ curl -sL https://deb.nodesource.com/setup_16.x | sudo -E bash -
    $ sudo apt-get install -y nodejs

Node-RED sera ensuite installé à l'aide de la commande suivante : 

    $ sudo npm install -g --unsafe-perm node-red

Il sera alors possible de lancer manuellement Node-RED en tapant la commande `node-red` dans le terminal. 

## Lancement automatique au démarrage

Pour mettre en place un serveur d'automatisation autonome, il serait souhaitable que Node-RED se lance automatiquement au démarrage du SBC. Nous allons ainsi créer un service réalisant cette tâche. Pour ce faire nous allons avoir besoin de **nano** (ou n'importe quel autre éditeur de texte).

    $ sudo apt install nano -y

On crée ensuite le fichier **node-red.service**

    $ sudo nano /etc/systemd/system/node-red.service

Ce fichier contiendra les informations suivantes (**ATTENTION** à bien remplacer le *USERNAME* par votre username)

    [Unit]
	Description=Node-RED
	After=syslog.target network.target

	[Service]
	ExecStart=/usr/bin/node-red --max-old-space-size=128 -v 
	Restart=on-failure
	KillSignal=SIGINT

	#log output to syslog as 'node-red'
	SyslogIdentifier=node-red
	StandardOutput=syslog

	WorkingDirectory=/home/USERNAME/
	User=USERNAME
	Group=root

	[Install]
	WantedBy=multi-user.target

Pour tester si le service fonctionne correctement nous allons le démarrer et vérifier si son status est en *running*

	$ sudo systemctl start node-red
	$ sudo systemctl status node-red

Si le service fonctionne correctement, il pourra être activé à l'aide de la commande suivante : 

	$ sudo systemctl enable node-red

## Installation sur Windows (non recommandé)

[Guide officiel](https://nodered.org/docs/getting-started/windows)

## Installation sur linux (pour gagner du temps)

[Guide officiel](https://nodered.org/docs/getting-started/raspberrypi)

Il n'est PAS recommandé d'utiliser le script d'installation ! Bien qu'il permette d'automatiquement installer et lancer Node-RED au démarrage, ce dernier peut provoquer des conflits avec les autres logiciels basés sur NodeJS. Le script va en effet commencer par désinstaller Node-RED, NodeJS etc... pour ensuite les réinstaller. La version réinstallée risque de ne pas être compatible avec la version minimale requise par les autres applications. 

## Et Android ? 

Il est possible d'avoir accès à un émulateur de terminal sur Android en utilisant l'application [termux](https://termux.com/). Les fonctionnalités ne seront pas aussi avancées que sur un ordinateur ou un SBC mais il est tout de même possible d'utiliser de nombreux logiciels linux sur votre téléphone. Il est en outre possible de "contrôler" votre téléphone depuis le terminal pour allumer la lampe de poche, utiliser l'appareil photo, récupérer votre position GPS, lire/envoyer des SMS, ... Vous aurez pour ce faire besoin du plugin [termux-api](https://wiki.termux.com/wiki/Termux:API)
Cela est très pratique pour réaliser des tests rapides/débug sur le terrain lorsque l'on n'a pas accès à un "vrai" ordinateur ou simplement fabriquer un serveur d'automatisation compact, puissant, mais surtout portable.

Vous trouverez plus d'infos sur l'installation et l'utilisation de termux dans [cette vidéo](https://youtu.be/09DnVg2HtNI)

## Configuration de Node-RED

Node-RED peut directement être utilisé après avoir été installé avec la commande `npm install -g --unsafe-perm node-red`. Il est cependant préférable d'ajuster certains paramètres avant de l'employer pour le sécuriser et définir différentes préférences utilisateur. Il existe deux moyens de changers les paramètres de Node-RED. La méthode automatique est simple d'utilisation et rapide, mais elle n'est adaptée que lors d'une nouvelle installation de Node-RED. Si l'on souhaite modifier la configuration d'un serveur déjà en fonctionnement ou rajouter de nouvelles fonctionnalités après une mise à jour, il sera préférable de manuellement modifier le fichier **settings.js** à l'aide d'un éditeur de texte.

### Méthode automatique

Lancer l'utilitaire de configuration à l'aide de la commande suivante : 

    $ node-red admin init

L'utilitaire va ensuite nous guider dans le processus de configuration : 

- Settings file : · /root/.node-red/settings.js
- Overwrite : **YES**
- User security : **YES**
- Username : *nom d'utilisateur*
- Password : *mot de passe*
- User permissions : full access
- Another user : **NO**
- Project feature : **NO**
- Flow file name : flow.json
- Passphrase : *un autre mot de passe* **DIFFERENT** du mot de passe utilisateur ! La passphrase sera écrite en clair dans le fichier de settings tandis que le mot de passe utilisateur sera stocké sous forme de hash. Cela poserait donc un risque de sécurité d'utiliser le même mot de passe.
- Theme : default
- Text editor : monaco
- Load external modules : **YES**

### Méthode manuelle

[Guide officiel](https://nodered.org/docs/user-guide/runtime/configuration)

La méthode manuelle consiste à éditer le fichier settings.js pour décommenter les paramètres à activer ou pour modifier leurs valeurs. Le rôle des différents paramètres est décrit dans le fichier de configuration ainsi que dans la documentation officielle. Pour activer un paramètre les caractères `//` doivent être retirés. 


#### Exemple pour sécuriser Node-RED

Avant d'éditer le fichier de configuration nous allons hasher notre mot de passe administrateur avec la commande : 

    $ node-red admin hash-pw

Une fois le mot de passe entré, la commande devrait renvoyer une chaine de caractère similaire à celle-ci : `$2b$08$emSBNstpUiTpepvsVWT62O4/0pfLB247Gat59PwOXxqw203i2vz6y`.

*Rem : ce hash est donné à titre indicatif, il est important de bien copier le hash qui sera renvoyé dans VOTRE terminal*

Le fichier de configuration peut ensuite être édité à l'aide de la commande suivante : 

    $ sudo nano ~/.node-red/settings.js

Descendre dans le document jusqu'aux lignes 

    /*******************************************************************************                                                                              
     * Security                                                                                                                                                   
     *  - adminAuth                                                                                                                                               
     *  - https                                                                                                                                                   
     *  - httpsRefreshInterval                                                                                                                                    
     *  - requireHttps                                                                                                                                            
     *  - httpNodeAuth                                                                                                                                            
     *  - httpStaticAuth                                                                                                                                          
     ******************************************************************************/                                                                              
                                                                                                                                                              
        /** To password protect the Node-RED editor and admin API, the following                                                                                  
         * property can be used. See http://nodered.org/docs/security.html for details.                                                                           
         */                                                                                                                                                       
                                                                                                                                                              
       // adminAuth: {                                                                                                                                            
       //     "type": "credentials",                                                                                                                              
       //     "users": [                                                                                                                                          
       //         {                                                                                                                                               
       //             "username": "admin", 
       //             "password": "$2a$08$zZWtXTja0fB1pzD4sHCMyOCMYz2Z6dNbM6tl8sJogENOMcxWV9DN.",                                                                 
       //             "permissions": "*"                                                                                                                          
       //         }                                                                                                                                               
       //     ]                                                                                                                                                   
       // },                                                                                                                                                      
                                                                                                                       
Vous retrouverez également un peu plus bas les lignes 

      //httpNodeAuth: {user:"user",pass:"$2a$08$zZWtXTja0fB1pzD4sHCMyOCMYz2Z6dNbM6tl8sJogENOMcxWV9DN."},                                                        
      //httpStaticAuth: {user:"user",pass:"$2a$08$zZWtXTja0fB1pzD4sHCMyOCMYz2Z6dNbM6tl8sJogENOMcxWV9DN."},   

Décommentez les lignes relatives à **l'admin auth**, **httpNodeAuth** et **httpStaticAuth**. 

Remplacez le **username** et **user** par un nom d'utilisateur de votre choix.

Remplacez le **password** par le hash de votre mot de passe précédemment généré.

Le fichier de configuration devrait ressembler à ceci : 

    ...
    adminAuth: {
        "type": "credentials",
        "users": [
            {
                "username": "VOTRE USERNAME",
                "password": "$2b$08$emSBNstpUiTpepvsVWT62O4/0pfLB247Gat59PwOXxqw203i2vz6y",
                "permissions": "*"
            }
        ]
    },
    ...
    httpNodeAuth: {user:"VOTRE USERNAME",pass:"$2b$08$emSBNstpUiTpepvsVWT62O4/0pfLB247Gat59PwOXxqw203i2vz6y"},
    httpStaticAuth: {user:"VOTRE USERNAME",pass:"$2b$08$emSBNstpUiTpepvsVWT62O4/0pfLB247Gat59PwOXxqw203i2vz6y"},
    ...

Fermer l'éditeur 

    CTRL + O
    CTRL + X

Relancer Node-RED 

    sudo systemctl restart node-red

# Mosquitto (Broker MQTT)

Installation de mosquitto

    $ sudo apt update
    $ sudo apt upgrade -y
    $ sudo apt install mosquitto

Il est possible que par défaut mosquitto n'autorise pas les connexion autre qu'en localhost. Il sera alors nécessaire d'éditer le fichier de configuration.

    $ sudo nano /etc/mosquitto/mosquitto.conf

ajouter 

    listener 1883 0.0.0.0
    allow_anonymous true 

redémarrer mosquitto 

    $ sudo systemctl restart mosquitto 
