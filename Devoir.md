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

<img src="https://github.com/botabotlab/Bioautomatique/blob/main/devoirs/img/D1E1.png" width="25%">

### Exercice 2

À partir du flow suivant :  

<img src="https://github.com/botabotlab/Bioautomatique/blob/main/devoirs/img/D1E2.png" width="25%">

    [{"id":"5528e4ec879aadba","type":"group","z":"82ceb1e5a5058e2e","name":"Ex. 2","style":{"stroke":"#000000","fill":"#7fb7df","fill-opacity":"0.49","label":true,"color":"#000000"},"nodes":["2241616d0c887480","574750c2736abe52","efc535e7e54067aa","0c098a7990d78657","a34ccde87f976b6b"],"env":[],"x":58,"y":563,"w":858,"h":284},{"id":"2241616d0c887480","type":"group","z":"82ceb1e5a5058e2e","g":"5528e4ec879aadba","name":"Do not change !","style":{"stroke":"#000000","fill":"#ff7f7f","fill-opacity":"0.49","label":true,"color":"#000000"},"nodes":["26dce484e642644c","467f5655f81c8421","9f8a9ecce0d02a5e","c5763977a42aac0c","6820169000edda6c"],"env":[],"x":84,"y":589,"w":412,"h":232},{"id":"26dce484e642644c","type":"inject","z":"82ceb1e5a5058e2e","g":"2241616d0c887480","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"room1","payload":"25°C","payloadType":"str","x":200,"y":630,"wires":[["6820169000edda6c"]]},{"id":"467f5655f81c8421","type":"inject","z":"82ceb1e5a5058e2e","g":"2241616d0c887480","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"room2","payload":"50%HR","payloadType":"str","x":210,"y":670,"wires":[["6820169000edda6c"]]},{"id":"9f8a9ecce0d02a5e","type":"inject","z":"82ceb1e5a5058e2e","g":"2241616d0c887480","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"room2","payload":"75%HR","payloadType":"str","x":210,"y":780,"wires":[["6820169000edda6c"]]},{"id":"c5763977a42aac0c","type":"inject","z":"82ceb1e5a5058e2e","g":"2241616d0c887480","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"room2","payload":"20°C","payloadType":"str","x":200,"y":740,"wires":[["6820169000edda6c"]]},{"id":"6820169000edda6c","type":"function","z":"82ceb1e5a5058e2e","g":"2241616d0c887480","name":"Fake Input","func":"\nreturn msg;","outputs":1,"noerr":0,"initialize":"","finalize":"","libs":[],"x":400,"y":700,"wires":[[]]},{"id":"574750c2736abe52","type":"debug","z":"82ceb1e5a5058e2e","g":"5528e4ec879aadba","name":"Temp Room 1","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","targetType":"msg","statusVal":"","statusType":"auto","x":790,"y":610,"wires":[]},{"id":"efc535e7e54067aa","type":"debug","z":"82ceb1e5a5058e2e","g":"5528e4ec879aadba","name":"Temp Room 2","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","targetType":"msg","statusVal":"","statusType":"auto","x":790,"y":750,"wires":[]},{"id":"0c098a7990d78657","type":"debug","z":"82ceb1e5a5058e2e","g":"5528e4ec879aadba","name":"Hum Room 1","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","targetType":"msg","statusVal":"","statusType":"auto","x":780,"y":650,"wires":[]},{"id":"a34ccde87f976b6b","type":"debug","z":"82ceb1e5a5058e2e","g":"5528e4ec879aadba","name":"Hum Room 2","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","targetType":"msg","statusVal":"","statusType":"auto","x":780,"y":790,"wires":[]}]

Trouver un moyen pour que la node debug *Temp Room 1* affiche 25°C, *Hum Room 1* affiche 50%HR etc... en utilisant **UNIQUEMENT** des nodes **switch**

### Exercice 3

À partir du flow suivant : 

<img src="https://github.com/botabotlab/Bioautomatique/blob/main/devoirs/img/D1E3.png" width="25%">

    [{"id":"1609da1108b32072","type":"group","z":"82ceb1e5a5058e2e","name":"Ex. 3","style":{"stroke":"#000000","fill":"#7fb7df","fill-opacity":"0.49","label":true,"color":"#000000"},"nodes":["d49a0a94341f16ed","7c043d358eb39390"],"env":[],"x":58,"y":1163,"w":478,"h":174},{"id":"d49a0a94341f16ed","type":"group","z":"82ceb1e5a5058e2e","g":"1609da1108b32072","name":"Do not change !","style":{"stroke":"#000000","fill":"#ff7f7f","fill-opacity":"0.49","label":true,"color":"#000000"},"nodes":["4ca23a71cd332978","48e251346d575767"],"env":[],"x":84,"y":1189,"w":212,"h":122},{"id":"4ca23a71cd332978","type":"function","z":"82ceb1e5a5058e2e","g":"d49a0a94341f16ed","name":"Random Val","func":"function randomIntFromInterval(min, max) {\n  return Math.floor(Math.random() * (max - min + 1) + min)\n}\n\nconst output = randomIntFromInterval(0, 1023) + \" Rel. unit\";\n\nreturn {payload : output};","outputs":1,"noerr":0,"initialize":"","finalize":"","libs":[],"x":200,"y":1270,"wires":[[]]},{"id":"48e251346d575767","type":"inject","z":"82ceb1e5a5058e2e","g":"d49a0a94341f16ed","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":190,"y":1230,"wires":[["4ca23a71cd332978"]]},{"id":"7c043d358eb39390","type":"debug","z":"82ceb1e5a5058e2e","g":"1609da1108b32072","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"false","statusVal":"","statusType":"auto","x":420,"y":1250,"wires":[]}]

Trouver un moyen pour convertir les unités relatives allant de 0 à 1023 en un pourcentage allant de 0 à 100 en utilisant **UNIQUEMENT** des nodes **change** et **range**

Par exemple l'input *"770 Rel. unit"* devrait donner l'output *75*. Vous allez devoir pour ce faire trouver un moyen de retirer l'indication "Rel. unit" et mapper les valeurs 0-1023 vers 0-100.

### Exercice 4