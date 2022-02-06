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

Pour mettre en place un serveur d'automatisation autonome, il serai souhaitable que Node-RED se lance automatiquement au démarrage du SBC. Nous allons ainsi créer un service réalisant cette tâche. Pour ce faire nous allons avoir besoin de **nano** (ou n'importe quel autre éditeur de texte).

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

Il n'est PAS recommandé d'utiliser le script d'installation ! Bien qu'il permette d'automatiquement installer et lancer Node-RED au démarrage, ce dernier peut provoquer des conflits avec les autres logiciels basé sur NodeJS. Le script va en effet commencer par désinstaller Node-RED, NodeJS etc... pour ensuite les réinstaller. La version réinstallée risque de ne pas être compatible avec la version minimale requise par les autres applications. 
