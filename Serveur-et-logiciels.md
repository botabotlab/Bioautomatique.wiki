# Matériel

* Single Board Computer
* Carte SD
* USB to serial adapter 
* Alimentation 5V 2A (micro USB ou type C)
* Ecran, cable HDMI, clavier, souris

#  Linux sur un SBC

## C'est quoi un Single Board Computer ?

[Vidéo de référence](https://youtu.be/Jz3qIB62Gg4)

## Installation de Linux

[Vidéo de référence](https://youtu.be/AMS-hH0KoLg)

Téléchargement de l'OS
- [Raspberry Pi](https://www.raspberrypi.com/software/operating-systems/)
- [Autres SBC](https://www.armbian.com/download/)

Préparation de la carte SD
 - [RaspberryPi imager ](https://www.raspberrypi.com/software/)
 - [Balena Etcher](https://www.balena.io/etcher/)

## Setup du SBC

[Vidéo de référence](https://youtu.be/mAkHGxhrVCg)

# Node-RED

## Installation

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

## Mosquitto (MQTT)

    $ sudo apt install mosquitto -y
    $ nano /etc/mosquitto/mosquitto.conf

    #Ajouter à la fin du texte
    allow_anonymous true  
	bind_address 0.0.0.0

### Base de données 

Installation de InlfuxDB

	$ sudo apt install influxdb -y
	$ sudo apt install influxdb-client
	$ sudo nano /etc/influxdb/influxdb.conf
	# Décommenter dans [http] :
	enabled = true
	bind-adress = ":8086"

Setup de influx DB

    $ influx
	CREATE USER "user" WITH PASSWORD 'password' WITH ALL PRIVILEGES
	show users
	
	CREATE DATABASE NOMDB
	show databases
	 
### Présentation des données 

Installation de grafana 

	$ wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
	$ sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
	$ sudo apt update
	$ sudo apt install grafana -y 
	$ sudo systemctl start grafana-server

Setup de grafana

	 >Config > Data source (ou Add data source menu d'origine)
	 Name : NOM de la BD
	 > Cocher Basic Auth
	> Remplir Basic Auth Details
	> Remplir InfluxDB Details avec NOM de la BD et user login
	Save and TEST