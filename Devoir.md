# Matériel

* Accès à un serveur Node-RED (sur SBC ou voir Discord)

# 1. Utilisation des Nodes

## Common nodes

### Exercice 1

Créer un groupe (CTRL + MAJ + G) contenant **3** nodes *inject* connectées à **1** node *debug*. Les nodes *inject* devront injecter respectivement : 
* La string "Hello World" lorsque l'on clique dessus
* Le chiffre 42 lorsque l'on clique dessus
* Un timestamp automatiquement toutes les 10 secondes

Exemple : 

<img src="https://github.com/botabotlab/Bioautomatique/blob/main/devoirs/img/D1E1.png" width="35%">

### Exercice 2

À partir du flow suivant :  

<img src="https://github.com/botabotlab/Bioautomatique/blob/main/devoirs/img/D1E2.png" width="35%">

    [{"id":"5528e4ec879aadba","type":"group","z":"82ceb1e5a5058e2e","name":"Ex. 2","style":{"stroke":"#000000","fill":"#7fb7df","fill-opacity":"0.49","label":true,"color":"#000000"},"nodes":["2241616d0c887480","574750c2736abe52","efc535e7e54067aa","0c098a7990d78657","a34ccde87f976b6b"],"env":[],"x":58,"y":563,"w":858,"h":284},{"id":"2241616d0c887480","type":"group","z":"82ceb1e5a5058e2e","g":"5528e4ec879aadba","name":"Do not change !","style":{"stroke":"#000000","fill":"#ff7f7f","fill-opacity":"0.49","label":true,"color":"#000000"},"nodes":["26dce484e642644c","467f5655f81c8421","9f8a9ecce0d02a5e","c5763977a42aac0c","6820169000edda6c"],"env":[],"x":84,"y":589,"w":412,"h":232},{"id":"26dce484e642644c","type":"inject","z":"82ceb1e5a5058e2e","g":"2241616d0c887480","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"room1","payload":"25°C","payloadType":"str","x":200,"y":630,"wires":[["6820169000edda6c"]]},{"id":"467f5655f81c8421","type":"inject","z":"82ceb1e5a5058e2e","g":"2241616d0c887480","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"room2","payload":"50%HR","payloadType":"str","x":210,"y":670,"wires":[["6820169000edda6c"]]},{"id":"9f8a9ecce0d02a5e","type":"inject","z":"82ceb1e5a5058e2e","g":"2241616d0c887480","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"room2","payload":"75%HR","payloadType":"str","x":210,"y":780,"wires":[["6820169000edda6c"]]},{"id":"c5763977a42aac0c","type":"inject","z":"82ceb1e5a5058e2e","g":"2241616d0c887480","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"room2","payload":"20°C","payloadType":"str","x":200,"y":740,"wires":[["6820169000edda6c"]]},{"id":"6820169000edda6c","type":"function","z":"82ceb1e5a5058e2e","g":"2241616d0c887480","name":"Fake Input","func":"\nreturn msg;","outputs":1,"noerr":0,"initialize":"","finalize":"","libs":[],"x":400,"y":700,"wires":[[]]},{"id":"574750c2736abe52","type":"debug","z":"82ceb1e5a5058e2e","g":"5528e4ec879aadba","name":"Temp Room 1","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","targetType":"msg","statusVal":"","statusType":"auto","x":790,"y":610,"wires":[]},{"id":"efc535e7e54067aa","type":"debug","z":"82ceb1e5a5058e2e","g":"5528e4ec879aadba","name":"Temp Room 2","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","targetType":"msg","statusVal":"","statusType":"auto","x":790,"y":750,"wires":[]},{"id":"0c098a7990d78657","type":"debug","z":"82ceb1e5a5058e2e","g":"5528e4ec879aadba","name":"Hum Room 1","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","targetType":"msg","statusVal":"","statusType":"auto","x":780,"y":650,"wires":[]},{"id":"a34ccde87f976b6b","type":"debug","z":"82ceb1e5a5058e2e","g":"5528e4ec879aadba","name":"Hum Room 2","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","targetType":"msg","statusVal":"","statusType":"auto","x":780,"y":790,"wires":[]}]

Trouver un moyen pour que la node debug *Temp Room 1* affiche 25°C, *Hum Room 1* affiche 50%HR etc... en utilisant **UNIQUEMENT** des nodes **switch**

### Exercice 3

À partir du flow suivant : 

<img src="https://github.com/botabotlab/Bioautomatique/blob/main/devoirs/img/D1E3.png" width="35%">

    [{"id":"1609da1108b32072","type":"group","z":"82ceb1e5a5058e2e","name":"Ex. 3","style":{"stroke":"#000000","fill":"#7fb7df","fill-opacity":"0.49","label":true,"color":"#000000"},"nodes":["d49a0a94341f16ed","7c043d358eb39390"],"env":[],"x":58,"y":1163,"w":478,"h":174},{"id":"d49a0a94341f16ed","type":"group","z":"82ceb1e5a5058e2e","g":"1609da1108b32072","name":"Do not change !","style":{"stroke":"#000000","fill":"#ff7f7f","fill-opacity":"0.49","label":true,"color":"#000000"},"nodes":["4ca23a71cd332978","48e251346d575767"],"env":[],"x":84,"y":1189,"w":212,"h":122},{"id":"4ca23a71cd332978","type":"function","z":"82ceb1e5a5058e2e","g":"d49a0a94341f16ed","name":"Random Val","func":"function randomIntFromInterval(min, max) {\n  return Math.floor(Math.random() * (max - min + 1) + min)\n}\n\nconst output = randomIntFromInterval(0, 1023) + \" Rel. unit\";\n\nreturn {payload : output};","outputs":1,"noerr":0,"initialize":"","finalize":"","libs":[],"x":200,"y":1270,"wires":[[]]},{"id":"48e251346d575767","type":"inject","z":"82ceb1e5a5058e2e","g":"d49a0a94341f16ed","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":190,"y":1230,"wires":[["4ca23a71cd332978"]]},{"id":"7c043d358eb39390","type":"debug","z":"82ceb1e5a5058e2e","g":"1609da1108b32072","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"false","statusVal":"","statusType":"auto","x":420,"y":1250,"wires":[]}]

Trouver un moyen pour convertir les unités relatives allant de 0 à 1023 en un pourcentage allant de 0 à 100 en utilisant **UNIQUEMENT** des nodes **change** et **range**

Par exemple l'input *"770 Rel. unit"* devrait donner l'output *75*. Vous allez devoir pour ce faire trouver un moyen de retirer l'indication "Rel. unit" et mapper les valeurs 0-1023 vers 0-100.

### Exercice 4

Créer des flows démontrant le fonctionnement des nodes : 
* **filter**
* **split**
* **join**
* **sort**
* **batch**

# 2. Programmation en JS

## Function

### Exercice 5 

Reproduire le fonctionnement de l'Ex. 2 en utilisant **UNIQUEMENT** une node *function*

### Exercice 6

Reproduire le fonctionnement de l'Ex. 3 en utilisant **UNIQUEMENT** une node *function*

### Exercice 7

A partir du flow suivant : 

<img src="https://github.com/botabotlab/Bioautomatique/blob/main/devoirs/img/D1E7.png" width="35%">

    [{"id":"1f542892fd4dd08b","type":"group","z":"82ceb1e5a5058e2e","name":"Ex 7","style":{"stroke":"#000000","fill":"#7fb7df","fill-opacity":"0.47","label":true,"color":"#000000"},"nodes":["e621f76fd2dbed02","7129b57562dc7a6b","2a94e088903a1207","c0ae42b23a9aa64b"],"env":[],"x":84,"y":1741.5,"w":762,"h":97},{"id":"e621f76fd2dbed02","type":"inject","z":"82ceb1e5a5058e2e","g":"1f542892fd4dd08b","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":190,"y":1790,"wires":[["7129b57562dc7a6b"]]},{"id":"7129b57562dc7a6b","type":"exec","z":"82ceb1e5a5058e2e","g":"1f542892fd4dd08b","command":"ping -c 1 google.com","addpay":"","append":"","useSpawn":"false","timer":"","winHide":false,"oldrc":false,"name":"","x":380,"y":1790,"wires":[["2a94e088903a1207"],[],[]]},{"id":"2a94e088903a1207","type":"function","z":"82ceb1e5a5058e2e","g":"1f542892fd4dd08b","name":"Extract Ping","func":"\nreturn msg;","outputs":1,"noerr":0,"initialize":"","finalize":"","libs":[],"x":570,"y":1790,"wires":[["c0ae42b23a9aa64b"]]},{"id":"c0ae42b23a9aa64b","type":"debug","z":"82ceb1e5a5058e2e","g":"1f542892fd4dd08b","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"false","statusVal":"","statusType":"auto","x":730,"y":1790,"wires":[]}]

Ecrire une fonction permetant d'extraire le ping du serveur de Google. En d'autres termes la node si la node *exec* produit l'output suivant 

<img src="https://github.com/botabotlab/Bioautomatique/blob/main/devoirs/img/D1E7A.png" width="20%">

votre node function devrait output ceci 

<img src="https://github.com/botabotlab/Bioautomatique/blob/main/devoirs/img/D1E7B.png" width="10%">

Un exemple de solution consisterait à *split* votre input de telle sorte que vous puissiez récupérer **time=10.7** pour ensuite récupérer **10.7** et rajouter **ms** dans le cas où il aurait été éliminé dans le processus de sélection. 

### Exercice 8

Créer une node function capable de transformer un timestamp (Unix Epoch) en une date (day/month/year). Exemple : si l'input est 1645812967880 l'output devrait être 25/2/2022.


# 3. Stockage

## context variables 

### Exercice 9

À l'aide d'une node **function** créer un compteur qui s'incrémente de 1 à chaque fois qu'il est déclenché par une node **inject**

### Exercice 10

A partir du flow suivant 

<img src="https://github.com/botabotlab/Bioautomatique/blob/main/devoirs/img/D1E10.png" width="35%">

    [{"id":"b314db90031b4abc","type":"group","z":"82ceb1e5a5058e2e","name":"Ex 10","style":{"stroke":"#000000","fill":"#7fb7df","fill-opacity":"0.47","label":true,"color":"#000000"},"nodes":["1676095d3c2759cc","d834075f0b837a5f","71ec8510b121e34f","40ab4b8669877aab","14393dde4b67c05e","8e03a58c5b27ca26","5b8d54c7668b23b6","c68d305e772d1936","54b1ea15f5e25bc5"],"env":[],"x":64,"y":1969,"w":752,"h":212},{"id":"1676095d3c2759cc","type":"inject","z":"82ceb1e5a5058e2e","g":"b314db90031b4abc","name":"Num1","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"10","payloadType":"num","x":160,"y":2010,"wires":[["d834075f0b837a5f"]]},{"id":"d834075f0b837a5f","type":"function","z":"82ceb1e5a5058e2e","g":"b314db90031b4abc","name":"Addition 1","func":"\nreturn msg;","outputs":1,"noerr":0,"initialize":"","finalize":"","libs":[],"x":310,"y":2030,"wires":[[]]},{"id":"71ec8510b121e34f","type":"inject","z":"82ceb1e5a5058e2e","g":"b314db90031b4abc","name":"Num2","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"20","payloadType":"num","x":160,"y":2050,"wires":[["d834075f0b837a5f"]]},{"id":"40ab4b8669877aab","type":"inject","z":"82ceb1e5a5058e2e","g":"b314db90031b4abc","name":"Num1","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"30","payloadType":"num","x":160,"y":2100,"wires":[["8e03a58c5b27ca26"]]},{"id":"14393dde4b67c05e","type":"inject","z":"82ceb1e5a5058e2e","g":"b314db90031b4abc","name":"Num2","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"40","payloadType":"num","x":160,"y":2140,"wires":[["8e03a58c5b27ca26"]]},{"id":"8e03a58c5b27ca26","type":"function","z":"82ceb1e5a5058e2e","g":"b314db90031b4abc","name":"Addition 2","func":"\nreturn msg;","outputs":1,"noerr":0,"initialize":"","finalize":"","libs":[],"x":310,"y":2120,"wires":[[]]},{"id":"5b8d54c7668b23b6","type":"function","z":"82ceb1e5a5058e2e","g":"b314db90031b4abc","name":"Multiplication","func":"\nreturn msg;","outputs":1,"noerr":0,"initialize":"","finalize":"","libs":[],"x":530,"y":2070,"wires":[["54b1ea15f5e25bc5"]]},{"id":"c68d305e772d1936","type":"inject","z":"82ceb1e5a5058e2e","g":"b314db90031b4abc","name":"GO","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payloadType":"date","x":360,"y":2070,"wires":[["5b8d54c7668b23b6"]]},{"id":"54b1ea15f5e25bc5","type":"debug","z":"82ceb1e5a5058e2e","g":"b314db90031b4abc","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"false","statusVal":"","statusType":"auto","x":700,"y":2070,"wires":[]}]

Programmer les nodes *Addition 1* et *Addition 2* de telle sorte qu'elles additionnent les deux chiffres qu'elle reçoivent en input. Ensuite programmer la node *Multiplication* pour qu'elle récupère et multiplie le résultat des précédentes nodes **SANS** connecter les nodes entre elles.

Ex : si l'on injecte Num 1(1) = 10, Num 2(1) = 20, Num 1(2) = 30, Num 2(2) = 40, lorsque l'on clique sur *GO* la node devrai output 2100.

## File storage

### Exercice 11

A partir du flow suivant créant des mesures artificielles 

    [{"id":"33f51e8786137b03","type":"group","z":"82ceb1e5a5058e2e","name":"Ex. 11","style":{"stroke":"#000000","fill":"#7fb7df","fill-opacity":"0.49","label":true,"color":"#000000"},"nodes":["64c120178da73621"],"env":[],"x":128,"y":2293,"w":264,"h":174},{"id":"64c120178da73621","type":"group","z":"82ceb1e5a5058e2e","g":"33f51e8786137b03","name":"Do not change !","style":{"stroke":"#000000","fill":"#ff7f7f","fill-opacity":"0.49","label":true,"color":"#000000"},"nodes":["07dbe3442d82adf6","8dfee2b35db43299"],"env":[],"x":154,"y":2319,"w":212,"h":122},{"id":"07dbe3442d82adf6","type":"function","z":"82ceb1e5a5058e2e","g":"64c120178da73621","name":"Random Val","func":"function randomIntFromInterval(min, max) {\n  return Math.floor(Math.random() * (max - min + 1) + min)\n}\n\nconst output = randomIntFromInterval(0, 1023);\n\nreturn {payload : output};","outputs":1,"noerr":0,"initialize":"","finalize":"","libs":[],"x":270,"y":2400,"wires":[[]]},{"id":"8dfee2b35db43299","type":"inject","z":"82ceb1e5a5058e2e","g":"64c120178da73621","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":260,"y":2360,"wires":[["07dbe3442d82adf6"]]}]

Créer un fichier log.txt enregistrant les valeurs (en séparant les mesures par un retour à là ligne Unix '\n'). Injecter 10 fausses mesures. Lire ensuire ce fichier et à l'aide d'une node **function** et récupérer la 5ème mesure.

# 4. External nodes

## Dashboard 

### Exercice 12

A partir du flow de l'exercice 2, créer deux **jauges** représentant la température des deux pièces ainsi **qu'un** graphique représentant l'humidité des deux pièces.

### Exercice 13 

Le pack de node `node-red-contrib-image-tools` est très pratique lorsque l'on est amené à manipuler des images. Ce dernier permet d'afficher, modifier et même d'analyser différents formats d'images.

<img src="https://github.com/botabotlab/Bioautomatique/blob/main/devoirs/img/D1E13.png" width="35%">

Installer la palette et essayer d'importer leur exemple **Decode barcodes** (le flow démo existe mais vous allez devoir le trouver par vous même). Importer le flow suivant et trouver le moyen d'enregrister l'image en noir et blanc, l'image devra porter le nom *logo.jpeg*

    [{"id":"cc28a07175e27d4c","type":"group","z":"82ceb1e5a5058e2e","name":"Ex 13","style":{"stroke":"#000000","fill":"#7fb7df","fill-opacity":"0.47","label":true,"color":"#000000"},"nodes":["75e3547e4ebcfd49","791b82f85867bea2","af56ac22a985d2e4"],"env":[],"x":84,"y":2539,"w":482,"h":82},{"id":"75e3547e4ebcfd49","type":"inject","z":"82ceb1e5a5058e2e","g":"cc28a07175e27d4c","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"https://avatars.githubusercontent.com/u/61827555?v=4","payloadType":"str","x":180,"y":2580,"wires":[["791b82f85867bea2"]]},{"id":"791b82f85867bea2","type":"jimp-image","z":"82ceb1e5a5058e2e","g":"cc28a07175e27d4c","name":"","data":"payload","dataType":"msg","ret":"img","parameter1":"","parameter1Type":"msg","parameter2":"","parameter2Type":"msg","parameter3":"","parameter3Type":"msg","parameter4":"","parameter4Type":"msg","parameter5":"","parameter5Type":"msg","parameter6":"","parameter6Type":"msg","parameter7":"","parameter7Type":"msg","parameter8":"","parameter8Type":"msg","sendProperty":"payload","sendPropertyType":"msg","parameterCount":0,"jimpFunction":"none","selectedJimpFunction":{"name":"none","fn":"none","description":"Just loads the image.","parameters":[]},"x":320,"y":2580,"wires":[["af56ac22a985d2e4"]]},{"id":"af56ac22a985d2e4","type":"image viewer","z":"82ceb1e5a5058e2e","g":"cc28a07175e27d4c","name":"","width":160,"data":"payload","dataType":"msg","active":true,"x":470,"y":2580,"wires":[[]]}]

### Exercice 14

L'utilisation d'une signature à l'aide d'un HMAC (keyed-Hash Message Authentication Code) ou "hash salé" permet de rapidement et facilement s'assurer de l'intégrité et l'authenticité d'un message. Cette technique est fréquemment employée lorsque l'on interagit avec une API pour s'assurer que les données n'ont pas été altérées ou qu'elles proviennent bien d'un serveur "authentique".

Considérons la chaine de carractère suivante "Ceci est un message authentique" que l'on souhaite envoyer à un autre appareil. Pour s'assurer que le message n'a pas été corrompu ou modifié, nous allons générer une signature en employant l'algorithme SHA256 ainsi que la clé privée suivante "password".
La signature générée sera "78ba78950bea143a2b26fcebf29a26954c7e3af0b39995f16cc9e8e298bb4a22". Cette signature est unique à notre message. Il sera virtuellement impossible de générer une signature similaire. 

Imaginons que notre serveur reçoive le message suivant '{data : "Exemple"}.d4ce4f3262655b634811a4d38c2e7e1c5de78e77e73eb42257ca903ab7baf13a' (le JSON avant le . correspond au message et la chaine de caractères après le le . est le HMAC-256) et que l'on connaisse la clé secrète qui a permis de générer la signature ("password"). Nous pouvons extraire le message `msg.payload.split(".")[0]` et générer une signature. Si la signature générée correspond à la signature théorique fournie avec le message alors ce dernier est authentique. Si elles ne correspondent pas, cela signifie que le message a été corrompu ou modifié. `if(hash_theo === new_has){return {payload : true}} else { return {payload : false}}` 

Exercice : créer un flow Node-RED capable de déterminer si le message suivant (généré avec la clé secrète : password123) est authentique ou non 

    {data : "important message", safe : true}.8f64cabe9488c7627f21a009890f30fe707af3f9010b90557a639256461f0857
