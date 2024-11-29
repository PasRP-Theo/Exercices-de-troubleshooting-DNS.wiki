# Situation 1
Identification du problème
Lors de l'exécution de la commande ping(client) www.woodytoys.lab, l'erreur suivante s'affiche :ping: google.com: Temporary failure in name resolution

Collecte des symptômes
Aucune conectivité dns avec le monde exterieur.
les pings et dig ne fonctionnent pas mais les dig -x oui
![image](https://github.com/user-attachments/assets/e1f0bd46-24e2-4458-8060-012a66042a0f)
![image](https://github.com/user-attachments/assets/033a9505-ed52-4016-8440-9989acb8e208)
l'ip dans le resolver n'est pas bonne, j'ai donc du la modifier et la mettre en 192.168.0.0
j'ai relancer le resovler en killant le precédent et les pings, dig et dig -x marchent
![image](https://github.com/user-attachments/assets/448a9f1b-501c-4da3-bb8a-1b5922f0c3a7)
![image](https://github.com/user-attachments/assets/bcc9883f-54b9-4e9b-92d1-2f93b6f80876)

# Situation 2
Identification du problème
Lors de l'exécution de la commande ping(client) www.woodytoys.lab ca fontionne mais lors de l'exécution de la commande ping(client) www.woodytoys.lab (http://www.woodytoys.lab/) L'erreur : ping: [www.woodytoys.lab](http://www.woodytoys.lab/): Name or service not known.