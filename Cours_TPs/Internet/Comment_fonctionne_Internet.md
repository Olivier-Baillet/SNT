<script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
<link rel="stylesheet" href="../../css/bordure.css">


# TP SNT – Comment fonctionne Internet ?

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

Internet est défini par le protocole IP (Internet Protocol), ensemble de normes qui permettent d’identifier et de nommer de façon uniforme tous les ordinateurs ou objets qui lui sont connectés.

Lorsque vous tapez dans la barre d'adresse de votre navigateur «https://www.wikipedia.org/», votre ordinateur va chercher à entrer en communication avec un autre ordinateur se trouvant probablement à des milliers de kilomètres de chez vous. Pour pouvoir établir cette communication, il faut bien sûr que les 2 ordinateurs soient « reliés ». (en réseau >>> Internet).

Afin de pouvoir s'identifier, tout ordinateur possède une adresse sur un réseau : son adresse IP.

Une adresse IPv4 est composée de quatre nombres séparés par des points. Chaque nombre est compris entre 0 et 255.

Exemple : `192.168.1.25`

 <div class="methode" markdown="1">
**Manipulation :**

a. Ouvrir l'invite de commandes Windows en recherchant `cmd` dans le menu Démarrer.  
b. Exécuter la commande suivante :

```
ipconfig
```

c. Trouver la **Carte Ethernet** utilisée pour accéder à Internet, relever son adresse IPv4.
</div>
**Questions :**

1) Quelle est l'adresse IPv4 de votre ordinateur ?    
2) Comparez votre adresse avec celle d'un camarade. Sont-elles identiques ?  
3) Plusieurs ordinateurs possèdent une adresse IP commençant par `192.168`. Avez-vous une idée, de ce que ça peut signifier ? 

## 1.2. L'adresse IP publique

L'adresse IP locale permet d'identifier un équipement au sein de son réseau local. Lorsqu'un ordinateur communique avec Internet, son réseau utilise généralement une adresse IP publique pour accéder aux services distants.

 <div class="methode" markdown="1">
**Manipulation :**

a. Ouvrir le site [WhatIsMyIP](https://www.whatismyip.com/).  
b. Relever l'adresse IP publique affichée.
</div>

**Questions :**

4) Votre adresse IP publique est-elle identique à votre adresse IP locale ?  
5) Comparez votre adresse IP publique avec celle d'un camarade.  
6) Comment expliquer que plusieurs ordinateurs puissent utiliser la même adresse IP publique ?  

 <div class="attention" markdown="1">

### **À retenir**

Une adresse IP locale permet d'identifier un équipement au sein d'un réseau local.

Une adresse IP publique permet d'identifier un point d'accès à Internet depuis l'extérieur du réseau.

</div>

# 2. DNS : retrouver l'adresse d'un serveur

Lorsque vous saisissez une adresse dans votre navigateur, par exemple `www.wikipedia.org`, vous utilisez un nom de domaine.

Les ordinateurs communiquent grâce aux adresses IP. Il faut donc pouvoir retrouver l'adresse IP associée à un nom de domaine.

Le **DNS (Domain Name System)** est un système qui permet notamment d'associer des noms de domaine à des adresses IP.

 <div class="methode" markdown="1">
### Manipulation

Dans l'invite de commandes, exécuter :

```
nslookup wikipedia.org
```

Puis :

```
nslookup google.com
```
</div>

### Questions

7) Quelle adresse IP est associée à `wikipedia.org` ?  
8) Quelle adresse IP est associée à `google.com` ?  
9) Pourquoi est-il plus pratique d'utiliser un nom de domaine plutôt qu'une adresse IP ?  

# 3. Tester la communication avec un serveur

La commande `ping` permet d'envoyer des messages de test à une machine distante et de mesurer le temps nécessaire pour obtenir une réponse.

Ce temps est appelé **temps de latence** ou temps aller-retour. Il est généralement mesuré en millisecondes (ms).

 <div class="methode" markdown="1">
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
</div>


<table>
  <thead>
    <tr>
      <th>Serveur</th>
      <th>Adresse IP obtenue</th>
      <th>Paquets envoyés</th>
      <th>Réponses reçues</th>
      <th>Temps moyen de réponse (ms)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>wikipedia.org</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>google.com</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>pixees.fr</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>


### Question
10) Comment expliquer les différences de temps de réponse entre les trois serveurs ? Quels facteurs peuvent influencer le temps nécessaire pour obtenir une réponse d'un serveur distant ?


 <div class="attention " markdown="1">

### **À retenir**

La commande `ping` utilise le protocole ICMP pour tester la communication avec une machine distante.

Elle permet notamment de mesurer un temps aller-retour et d'observer si les requêtes reçoivent une réponse.

Un serveur peut cependant bloquer les requêtes `ping` tout en restant accessible par d'autres moyens.

</div>

# 4. Le routage des paquets

Internet est constitué de nombreux réseaux interconnectés.

Les machines ne sont pas directement reliées les unes aux autres. Les paquets de données traversent différents équipements appelés **routeurs**.

Chaque routeur reçoit un paquet et choisit vers quel équipement le transmettre pour le rapprocher de sa destination.
 <div class="methode" markdown="1">
### Manipulation

Dans l'invite de commandes, exécuter :

```
tracert pixees.fr
```

Cette commande permet d'observer les différentes étapes du chemin emprunté vers le serveur.
</div>

### Questions

11) Quelle est l'adresse IP de destination affichée ?  
12) Combien de sauts sont nécessaires pour atteindre la destination ?  
13) Que représente chaque saut dans le résultat de la commande ?    
14) Pourquoi le paquet ne se rend-il pas directement de votre ordinateur au serveur ?  
15) Pensez-vous que tous les paquets envoyés vers un même serveur empruntent nécessairement le même chemin ?  

 <div class="attention " markdown="1">

### **À retenir**

Un **routeur** est un équipement qui permet de relier plusieurs réseaux et d'acheminer des paquets vers leur destination.

Le **routage** est le mécanisme qui permet aux routeurs de choisir le prochain équipement auquel transmettre un paquet.

</div>


# 5. Bilan

Compléter les phrases suivantes.

- Une machine connectée à Internet est identifiée grâce à une __________.
- Le protocole __________ permet de retrouver une adresse IP à partir d'un nom de domaine.
- Le protocole __________ permet d'adresser et d'acheminer les paquets.
- Un __________ permet de relier plusieurs réseaux et d'acheminer les paquets.
- Le protocole __________ permet de détecter les pertes et de reconstituer les données dans le bon ordre.
- La commande Windows permettant de tester la communication avec un serveur distant est __________.
- La commande Windows permettant d'observer les routeurs traversés est __________.
