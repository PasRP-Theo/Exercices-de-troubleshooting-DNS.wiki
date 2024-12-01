Ce travail consiste à débugger trois situations où le service DNS peut possiblement avoir des erreurs. 

Pour ce travail, j'ai utilisé diverses commandes:

* La commande cat
* Wireshark
* La commande ping
* Les commandes dig et dig -x
* Les commande named-checkconf et named-checkzone
* Les logs serveurs

Tout d'abord, avant chaque situation j'ai démarré le serveur dhcp en faisant dhcpd, le resovler et le soa en faisant named

-----------------------------------------------
# Situation 1
## Identification du problème
Lors de l'exécution de la commande ping(direction) 8.8.8.8 cela a fonctionné, mais lorsque je ping www.woodytoys.lab ou www.google.com l'erreur suivante s'affiche Temporary failure in name resolution
![image](https://github.com/user-attachments/assets/4ca9383c-9a6c-46ec-ac92-4695d7c92b1e)

grâce a cela, j'ai pu constater qu'il y a des problèmes qui peuvent affecter la direction

## Outils utilisés
j'ai utilisé la commande netstat -nltpu et ca m'indique que le dhcp est bien activé 
![image](https://github.com/user-attachments/assets/93ea69f9-b5bf-48b4-aa02-ec7da66c3d1a)

j'ai ensuite regarder les logs dans le soa et cela m'indique qu'il n'y a pas de lien entre le soa et le resovler
![image](https://github.com/user-attachments/assets/998a59cf-f7ee-4019-8205-ed2dd30020b3)

j'ai fais une capture whireshark entre le switch et le dhcp pour voir ce qu'il n'y a pas d'erreurs particulières
![image](https://github.com/user-attachments/assets/6aeb0c40-9e24-46c4-a03c-aa34bab3df47)

ensuite j'ai effectué une capture entre le switch et le resovler tout en pingant dans la direction et cela indique que le serveur DNS a reçu la requête mais a refusé de la traiter
![image](https://github.com/user-attachments/assets/bb1a9a44-9712-471c-bcf9-8f852151fe90)

je suis donc aller voir dans les fichiers du resolver et effectivement il y a un soucis d'ip 
![image](https://github.com/user-attachments/assets/823b8994-b660-45c5-b38d-4ceb744a40d8)


## Collecte des symptômes
Les requêtes sont bloquées au niveau du serveur DNS.
Cela indique une restriction dans les permissions de résolution DNS, probablement dans allow-query ou allow-recursion.

## Solution

j'ai changer dans la configuration du resolver en changeant l'ip 192.168.1.0 dans le allow recursion part 192.168.0.0
![image](https://github.com/user-attachments/assets/9a2b5f6e-c637-4c30-a495-9f1922d173d4)

## Vérification
une fois cette modification effectuée, le ping www.woodytoys.lab fonctionne
![image](https://github.com/user-attachments/assets/e9e6fc76-94c9-48df-92ca-96c2e65df58f)

-----------------------------------------------
# Situation 2
## Identification du problème
Lors de l'exécution de la commande ping(client) www.woodytoys.lab, l'erreur suivante s'affiche :ping: google.com: Temporary failure in name resolution
![image](https://github.com/user-attachments/assets/05a2fd2a-b8f6-4a6f-b831-191f77ad9e61)

j'ai tester des dig avec le soa mais les resulats etaitent connection refused
![image](https://github.com/user-attachments/assets/6cd35d9e-74a8-4aa3-b3d9-44f5cc4a257f)

j'ai donc fais des dig a partir du resovler pour voir ce qui ne tournait pas correctement
il trouve le domaine
![image](https://github.com/user-attachments/assets/8c01c189-608e-46f4-b4b0-7c8070e019ad)
il y a donc une erreur dans le soa
j'ai changé le liston-on 127.0.0.1/24 en liste-on any
![image](https://github.com/user-attachments/assets/11f1c2e2-2114-446c-942c-2ab6061216de)
et tous les pings fonctionnent et les digs aussi
## Outils utilisés

## Collecte des symptômes
Aucune conectivité dns avec le monde exterieur.
les pings et dig ne fonctionnent pas mais les dig -x oui
![image](https://github.com/user-attachments/assets/e1f0bd46-24e2-4458-8060-012a66042a0f)
![image](https://github.com/user-attachments/assets/033a9505-ed52-4016-8440-9989acb8e208)
l'ip dans le resolver n'est pas bonne, j'ai donc du la modifier et la mettre en 192.168.0.0
j'ai relancer le resovler en killant le precédent et les pings, dig et dig -x marchent
![image](https://github.com/user-attachments/assets/448a9f1b-501c-4da3-bb8a-1b5922f0c3a7)
![image](https://github.com/user-attachments/assets/bcc9883f-54b9-4e9b-92d1-2f93b6f80876)

## Solution

## Vérification



-----------------------------------------------
# Situation 3
## Identification du problème
Lors de l'exécution de la commande ping google.com ca fontionne mais lors de l'exécution de la commande ping [www.woodytoys.lab](http://www.woodytoys.lab/) L'erreur : ping: [www.woodytoys.lab](http://www.woodytoys.lab/): Name or service not known.
![image](https://github.com/user-attachments/assets/da156043-04ee-4568-a6a8-f87172c1e139)

j'ai ajouté cette zone dans le resovler afin qu'il forward bien la requete
zone "woodytoys.lab" IN {
type forward;
forwarders { 192.168.0.3; };
forward only;
};

et le ping fonctionne bien
![image](https://github.com/user-attachments/assets/19d9a233-191c-48dd-8d22-5fdf1288924e)
## Outils utilisés

## Collecte des symptômes

## Solution

## Vérification
