# Matériel

* Accès à un serveur Node-RED (sur SBC ou voir Discord)

# 1. Utilisation des Nodes

## Common

Créer un groupe (CTRL + MAJ + G) contenant **3** nodes *inject* connectées à **1** node *debug*. Les nodes *inject* devront injecter respectivement : 
* La string "Hello World" lorsque l'on clique dessus
* Le chiffre 42 lorsque l'on clique dessus
* Un timestamp automatiquement toutes les 10 secondes