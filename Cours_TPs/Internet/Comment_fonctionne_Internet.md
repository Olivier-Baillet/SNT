# TP SNT – Comment fonctionne Internet ?

**Durée : 1 h 20**

**Thème : Internet – Protocoles TCP/IP, adressage et routage**

## Objectifs

À la fin de ce TP, je dois être capable de :

- Identifier une adresse IP et distinguer une adresse IP locale d'une adresse IP publique.
- Comprendre le rôle du DNS dans la communication sur Internet.
- Utiliser des commandes pour tester la communication avec un serveur distant.
- Comprendre le rôle des routeurs dans l'acheminement des paquets.
- Expliquer le rôle des protocoles IP et TCP dans la transmission des données.

# 1. Identifier une machine sur Internet

## 1.1. L'adresse IP locale

Chaque équipement connecté à un réseau possède une ou plusieurs adresses IP qui permettent de l'identifier dans le contexte des échanges réseau.

Une adresse IPv4 est composée de quatre nombres séparés par des points. Chaque nombre est compris entre 0 et 255.

Exemple : `192.168.1.25`

**Manipulation :**

1. Ouvrir l'invite de commandes Windows en recherchant `cmd` dans le menu Démarrer.
2. Exécuter la commande suivante :

```
ipconfig
```

1. 
2. 
3. Trouver la **carte réseau sans Wi-Fi** utilisée pour accéder à Internet, relever son adresse IPv4.

**Questions :**

1. Quelle est l'adresse IPv4 de votre ordinateur ?
2. Comparez votre adresse avec celle d'un camarade. Sont-elles identiques ?
3. Plusieurs ordinateurs possèdent une adresse IP commençant par `192.168`. Avez-vous une idée, de ce qu’on peut en déduire sur le type de réseau auquel ils sont connectés ? 

## 1.2. L'adresse IP publique

L'adresse IP locale permet d'identifier un équipement au sein de son réseau local. Lorsqu'un ordinateur communique avec Internet, son réseau utilise généralement une adresse IP publique pour accéder aux services distants.

**Manipulation :**

1. Ouvrir le site [WhatIsMyIP](https://www.whatismyip.com/).
2. Relever l'adresse IP publique affichée.

**Questions :**

1. Votre adresse IP publique est-elle identique à votre adresse IP locale ?
2. Comparez votre adresse IP publique avec celle d'un camarade.
3. Comment expliquer que plusieurs ordinateurs puissent utiliser la même adresse IP publique ?

<aside>

### **À retenir**

Une adresse IP locale permet d'identifier un équipement au sein d'un réseau local.

Une adresse IP publique permet d'identifier un point d'accès à Internet depuis l'extérieur du réseau.

</aside>

# 2. DNS : retrouver l'adresse d'un serveur

Lorsque vous saisissez une adresse dans votre navigateur, par exemple `www.wikipedia.org`, vous utilisez un nom de domaine.

Les ordinateurs communiquent grâce aux adresses IP. Il faut donc pouvoir retrouver l'adresse IP associée à un nom de domaine.

Le **DNS (Domain Name System)** est un système qui permet notamment d'associer des noms de domaine à des adresses IP.

### Manipulation

Dans l'invite de commandes, exécuter :

```
nslookup wikipedia.org
```

Puis :

```
nslookup google.com
```

### Questions

1. Quelle adresse IP est associée à `wikipedia.org` ?
2. Quelle adresse IP est associée à `google.com` ?
3. Quel est le rôle du DNS ?
4. Pourquoi est-il plus pratique d'utiliser un nom de domaine plutôt qu'une adresse IP ?

# 3. Tester la communication avec un serveur

La commande `ping` permet d'envoyer des messages de test à une machine distante et de mesurer le temps nécessaire pour obtenir une réponse.

Ce temps est appelé **temps de latence** ou temps aller-retour. Il est généralement mesuré en millisecondes (ms).

### Manipulation

Exécuter les commandes suivantes :

```
ping wikipedia.org
```

```
ping google.com
```

```
ping pixees.fr
```

Pour chaque commande, observer :

- L'adresse IP obtenue.
- Le nombre de paquets envoyés.
- Le nombre de réponses reçues.
- Le temps moyen de réponse.

### Questions

1. Quelle adresse IP est obtenue pour chaque serveur ?
2. Combien de paquets ont été envoyés et combien ont reçu une réponse ?
3. Quel est le temps moyen de réponse pour chaque serveur ?
4. Quel serveur répond le plus rapidement ?
5. Comment expliquer les différences de temps de réponse ?
6. Si un serveur ne répond pas à la commande `ping`, peut-on en conclure qu'il est inaccessible depuis un navigateur ? Justifier.

<aside>

### **À retenir**

La commande `ping` utilise le protocole ICMP pour tester la communication avec une machine distante.

Elle permet notamment de mesurer un temps aller-retour et d'observer si les requêtes reçoivent une réponse.

Un serveur peut cependant bloquer les requêtes `ping` tout en restant accessible par d'autres moyens.

</aside>

# 4. Le routage des paquets

Internet est constitué de nombreux réseaux interconnectés.

Les machines ne sont pas directement reliées les unes aux autres. Les paquets de données traversent différents équipements appelés **routeurs**.

Chaque routeur reçoit un paquet et choisit vers quel équipement le transmettre pour le rapprocher de sa destination.

### Manipulation

Dans l'invite de commandes, exécuter :

```
tracert pixees.fr
```

Cette commande permet d'observer les différentes étapes du chemin emprunté vers le serveur.

### Questions

1. Quelle est l'adresse IP de destination affichée ?
2. Combien de sauts sont nécessaires pour atteindre la destination ?
3. Que représente chaque saut dans le résultat de la commande ?
4. Pourquoi le paquet ne se rend-il pas directement de votre ordinateur au serveur ?
5. Tous les routeurs affichent-ils un temps de réponse ? Comment expliquer les éventuelles absences de réponse ?
6. Pensez-vous que tous les paquets envoyés vers un même serveur empruntent nécessairement le même chemin ?

<aside>

### **À retenir**

Un **routeur** est un équipement qui permet de relier plusieurs réseaux et d'acheminer des paquets vers leur destination.

Le **routage** est le mécanisme qui permet aux routeurs de choisir le prochain équipement auquel transmettre un paquet.

</aside>

# 5. Simulation : envoyer un message par paquets

Nous allons utiliser une simulation pour comprendre comment les informations circulent sur Internet.

Lien : [Pixees – Paquets et encapsulation TCP/IP](https://pixees.fr/informatiquelycee/outils_snt/paquets/)

## 5.1. Découper un message

### **Manipulation :**

1. Ouvrir la simulation.
2. Saisir un message de votre choix.
3. Choisir une taille de paquet permettant de découper le message en plusieurs morceaux.
4. Lancer l'envoi et observer les différentes étapes.

### **Questions :**

1. Pourquoi le message est-il découpé en plusieurs paquets ?
2. Que contient chaque paquet ?
3. Que deviennent les données à leur arrivée sur l'ordinateur destinataire ?
4. Pourquoi faut-il pouvoir remettre les paquets dans le bon ordre ?

## 5.2. Comprendre les protocoles IP et TCP

Dans la simulation, observer l'encapsulation des données.

### **Questions :**

1. Quelles informations sont ajoutées par le protocole IP ?
2. Quel est le rôle de l'en-tête TCP ?
3. Quel protocole permet d'acheminer les paquets vers leur destination ?
4. Quel protocole permet de retrouver les données dans le bon ordre et de détecter les pertes ?

## 5.3. Simuler une perte de paquet

### **Manipulation :**

1. Activer l'option permettant de simuler une perte de paquet.
2. Lancer un nouvel envoi.
3. Observer ce qui se passe lorsqu'un paquet est perdu.
4. Observer le comportement du protocole TCP.

### **Questions :**

1. Que se passe-t-il lorsqu'un paquet est perdu ?
2. Comment l'émetteur peut-il savoir que les données n'ont pas été reçues correctement ?
3. Que fait TCP pour permettre au destinataire de reconstruire le message ?
4. Pourquoi TCP permet-il une transmission fiable même si certains paquets sont perdus ?

# 6. Bilan

Compléter les phrases suivantes.

- Une machine connectée à Internet est identifiée grâce à une __________.
- Le protocole __________ permet de retrouver une adresse IP à partir d'un nom de domaine.
- Le protocole __________ permet d'adresser et d'acheminer les paquets.
- Un __________ permet de relier plusieurs réseaux et d'acheminer les paquets.
- Le protocole __________ permet de détecter les pertes et de reconstituer les données dans le bon ordre.
- La commande Windows permettant de tester la communication avec un serveur distant est __________.
- La commande Windows permettant d'observer les routeurs traversés est __________.

### **Question finale :**

Un ordinateur souhaite envoyer une photographie à un autre ordinateur situé à l'autre bout du monde.

Expliquer en quelques phrases comment les protocoles IP et TCP permettent de transmettre cette photographie à son destinataire.