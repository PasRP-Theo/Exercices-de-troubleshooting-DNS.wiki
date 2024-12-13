Tout d'abord, avant chaque situation j'ai démarré le serveur dhcp en faisant dhcpd, le resovler et le soa en faisant named

-----------------------------------------------
# TroubleShotting DNS

## Situation 1
### Identification du problème
Lors de l'exécution de la commande ping(direction) 8.8.8.8 cela a fonctionné, mais lorsque je ping www.woodytoys.lab ou www.google.com l'erreur suivante s'affiche Temporary failure in name resolution

![image](https://github.com/user-attachments/assets/4ca9383c-9a6c-46ec-ac92-4695d7c92b1e)

### Outils utilisés
j'ai utilisé la commande netstat -nltpu et ca m'indique que le dhcp est bien activé 
![image](https://github.com/user-attachments/assets/93ea69f9-b5bf-48b4-aa02-ec7da66c3d1a)

ensuite, j'ai fais un ping www.google.com mais cette fois-ci, j'ai activé les logs serveurs du soa et du resolver en utilsant la commande named -g en laissant les fenetres ouvertes pour obtenir ceci comme erreur allow-query-cache did not match
![image](https://github.com/user-attachments/assets/26e06af7-76a7-4b59-a4ff-f29b41fc9552)


j'ai ensuite regarder les logs dans le soa et cela m'indique comme erreur network unreachable resolving
![image](https://github.com/user-attachments/assets/998a59cf-f7ee-4019-8205-ed2dd30020b3)

j'ai fais une capture whireshark entre le switch et le dhcp pour voir ce qu'il n'y a pas d'erreurs particulières
![image](https://github.com/user-attachments/assets/6aeb0c40-9e24-46c4-a03c-aa34bab3df47)

ensuite j'ai effectué une capture entre le switch et le resovler tout en pingant dans la direction et cela indique que le serveur DNS a reçu la requête mais a refusé de la traiter
![image](https://github.com/user-attachments/assets/bb1a9a44-9712-471c-bcf9-8f852151fe90)

je suis donc aller voir dans les fichiers du resolver et effectivement il y a un soucis de configuration d'ip ce qui pourrait bloquer l'accès des utilisateurs ou des serveurs internes et empêcherait de faire des requêtes récursives, ce qui pourrait provoquer des interruptions de service.

![image](https://github.com/user-attachments/assets/823b8994-b660-45c5-b38d-4ceb744a40d8)


### Collecte des symptômes
Les requêtes sont bloquées au niveau du serveur DNS surement a cause d'une mauvaise configuration dans allow-query ou allow-recursion dans le resolver.

## Solution

j'ai changer dans la configuration du resolver en changeant l'ip 192.168.1.0 dans le allow recursion part 192.168.0.0
![image](https://github.com/user-attachments/assets/9a2b5f6e-c637-4c30-a495-9f1922d173d4)

### Vérification
une fois cette modification effectuée, le ping www.woodytoys.lab fonctionne
![image](https://github.com/user-attachments/assets/e9e6fc76-94c9-48df-92ca-96c2e65df58f)

-----------------------------------------------
## Situation 2
### Identification du problème
Lors de l'exécution de la commande ping(client) www.woodytoys.lab, l'erreur suivante s'affiche name or service not known mais lors d'un ping www.google.com cela marchait, j'ai donc essayer un ping mail.woodytoys.lab et j'ai eu comme resultat cette erreur aussi name or service not known
![image](https://github.com/user-attachments/assets/05a2fd2a-b8f6-4a6f-b831-191f77ad9e61)


### Outils utilisés
j'ai donc testé un dig avec le soa afin de détecter des erreurs dans la configuration, et j'ai obtenu comme resulats connection refused
![image](https://github.com/user-attachments/assets/6cd35d9e-74a8-4aa3-b3d9-44f5cc4a257f)

j'ai ensuite regarder les logs dans le resovler, j'ai eu cela comme réponse et cela signifie que le serveur DNS tente d'atteindre d'autres serveurs avec des noms de domaine, mais il ne peut pas y accéder.
![image](https://github.com/user-attachments/assets/6a5109e1-c323-4e3c-94dd-19ecdded16c8)

j'ai donc fais des dig a partir du resovler pour voir ce qui ne tournait pas correctement
et en effet, il ne trouve pas le domaine
![image](https://github.com/user-attachments/assets/8c01c189-608e-46f4-b4b0-7c8070e019ad)

j'ai aussi fais une capture whire shark entre le resolver et le switch et cela met comme erreur network unreachable pour la zone woodytoys.lab
![image](https://github.com/user-attachments/assets/cae4e8d7-d801-47b7-b1e4-a3ec48d93c30)

on a un message d'erreur destintaion unreachable(port unreacheable) ce qui signifie que le soa est accessible mais qu'il ne reussit pas a répondre au port 53
ensuite les clients font des requêtes vers le SOA pour résoudre les noms de domaine www.woodytoys.lab et on a comme erreur, no such name ce qui peut nous indiquer que la zone woodytoys.zone peut etre mal configurée. 


### Collecte des symptômes
La configuration du fichier named.conf dans le SOA.

### Solution
j'ai changé le liston-on 127.0.0.1/24 en listen-on 192.168.0.3 ; 127.0.0.1; ainsi que le allow-query en 192.168.0.0/24; localhost dans les options du named.conf du SOA, cela permet au serveur d’écouter à la fois sur l’adresse 192.168.0.3 et sur localhost. La modification de allow-query à 192.168.0.0/24; localhost; autorise les requêtes provenant de votre réseau local et de la machine locale.
![image](https://github.com/user-attachments/assets/b0e963a5-b1d4-4f6f-9979-7d0ccb9e97f3)

Apres cette modification, les pings fonctionnent
![image](https://github.com/user-attachments/assets/8ca99378-49bc-4e7f-b92c-4ad01c4ea0cc)


-----------------------------------------------
## Situation 3
### Identification du problème
Lors de l'exécution de la commande ping www.google.com et le ping 8.8.8.8 fonctionne correctement mais lors de l'exécution de la commande ping www.woodytoys.lab cela indique l'erreur: ping: [www.woodytoys.lab](http://www.woodytoys.lab/): Name or service not known.

![image](https://github.com/user-attachments/assets/d81e1efc-0431-41fb-9a67-1d784f8ace6f)

![image](https://github.com/user-attachments/assets/da156043-04ee-4568-a6a8-f87172c1e139)

### Outils utilisés
j'ai ensuite regarder les logs dans le resovler, j'ai eu cela comme réponse et cela signifie que le serveur DNS tente d'atteindre d'autres serveurs pour résoudre des noms de domaine, mais ne peut pas y accéder.

![image](https://github.com/user-attachments/assets/923c1120-c1be-4888-b81e-ca6e5aaba28c)

j'ai aussi fais une capture whire shark entre le resolver et le switch et cela met comme erreur no such name pour la zone woodytoys.lab
![image](https://github.com/user-attachments/assets/f49b2764-d8c8-4df9-8561-b29b2f1a827b)

les clients font des requetes dns pour resoudre les noms mail.woodytoys.lab et www.woodytoys.lab et on a comme reponse no such name 
De plus, nous avons les logs qui nous montre qu'il n'y a aucune zone pour woodytoys.lab dans le resolver et donc les requetes pour ce domaine ne fonctionne pas et par conséquent les requetes pour le domaine echoue pour les services www et mail.
Les tentatives de résolution pour mail.woodytoys.lab nous montrent que le serveur DNS fait des requêtes vers des serveurs en amont, mais il n'y a aucune réponse valide obtenue. Cela montre une mauvaise configuration des zones DNS dans la configuration du resolver.

### Collecte des symptômes

mauvaise configuration dans named.conf du resolver

### Solution
je l'ai trouvé assez vide donc j'ai ajouté cette zone dans le resovler afin qu'il forward bien la requête
zone "woodytoys.lab" IN {
type forward;
forwarders { 192.168.0.3; };
forward only;
};

### Vérification
une fois ceci fait, j'ai refais un ping et cela a belle et bien fonctionner
![image](https://github.com/user-attachments/assets/19d9a233-191c-48dd-8d22-5fdf1288924e)









-------------------------


# Troubleshotting Web

## Situation 1
### Identification du problème
Apres avoir fait un links http://www.woodytoys.lab, cela fonctionnait
![image](https://github.com/user-attachments/assets/bc4bf896-1868-42fa-8236-70057f561e1f)

mais apres avoir faire un links http://blog.woodytoys.lab cela n'a pas fonctionner car ca nous renvoie sur l'interface de www.woodytoys.lab
![image](https://github.com/user-attachments/assets/13046dc6-b86f-46b1-bb92-92907db05019)


### Outils utilisés

j'ai donc ete faire un netstat -nlpu et on peut voir qu'il écoute sur deux port
![image](https://github.com/user-attachments/assets/e4ac6e85-b661-4939-834e-4e36775ac05d)

J'ai ensuite recuperer les informations d'une trace whireshark afin de regarder s'il y avait quelques choses d'anormale et visiblement, il n'y a rien a signalé car nous avons bien une requete et une reponse donc ce ne provient pas du dns
![image](https://github.com/user-attachments/assets/ca5c7dc4-fae7-4ec7-937b-113d1642d3db)

j'ai ensuite fais une apache2ctl -S ce qui me permettra d'avoir plus d'informations
![image](https://github.com/user-attachments/assets/22a33348-2534-4aca-a521-0720c4251512)
et on peut constater que www.woodytoys.lab ecoute bien sur le port 80 mais blog.woodytoys.lab ecoute lui sur le port 8000, on doit donc verifier si blog est bien configuré pour le port qu'il écoute

j'ai donc fais un links http://blog.woodytoys.lab:8000 et cela a fonctionné ce qui veut dire qu'il y a bien un virtualhost pour le site blog et qu'il est configuré sur le mauvais port
![image](https://github.com/user-attachments/assets/2fa5712a-36da-4b3b-9221-1f79725ba069)

je suis donc aller voir dans le fichier de configuration du virtualhost et effectivement le port était configurer en 8000 hors qu'il devrait etre en 80
![image](https://github.com/user-attachments/assets/8e979ab9-a1e6-4e96-91ea-2a5c8608138e)


### Collecte des symptômes

## Solution
il fallait juste changer le port 8000 dans le fichier de configuration en port 80

### Vérification
apres changement, le links http://blog.woodytoys.lab a fonctionné
![image](https://github.com/user-attachments/assets/1fbb5437-baaf-4855-b679-8dc3dde7ddbd)


-----------------------------------------

## Situation 2
### Identification du problème
Apres avoir fait un links http://www.woodytoys.lab, cela ne fonctionne pas car ca ne la trouve pas ou que c'est mal configuré
![image](https://github.com/user-attachments/assets/6017caee-0387-4ccd-b357-5ad49934dea5)

Et apres avoir faire un links http://blog.woodytoys.lab ca a marché
![image](https://github.com/user-attachments/assets/452d8c6b-2bac-4868-821b-3e1a460a7ac0)

### Outils utilisés
j'ai donc effecuté un links http://www.woodytoys.lab/index.html et cela a marché donc il y a surement une erreur dans la configuration de l'index.html de woodytoys.lab
![image](https://github.com/user-attachments/assets/0de452b7-027f-4923-9939-149ca2770b61)
je suis donc allé voir dans la configuration du virtual host de blog.woodytoys.lab si c'était bien configuré et l'erreur venait effectivement de la 

### Collecte des symptômes
je suis donc allé voir dans le virtualhost de www-woodytoys-lab.conf et il y a le directoryIndex qui n'est pas bon
![image](https://github.com/user-attachments/assets/a55f9c5c-b8f0-48ec-a1df-e7a5e81fc09f)
je l'ai changer en index.html


## Solution
changer la configuration du virtualhost de www-woodytoys-lab.conf
### Vérification

apres le changement, cela fonctionnait bien
![image](https://github.com/user-attachments/assets/ddae6581-88d8-4b1a-9d97-57b589413cb3)

