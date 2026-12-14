<script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
<link rel="stylesheet" href="../../css/bordure.css">



# 5. Simulation : envoyer un message par paquets

Nous allons utiliser une simulation pour comprendre comment les informations circulent sur Internet.

Lien : [Pixees – Paquets et encapsulation TCP/IP](https://pixees.fr/informatiquelycee/outils_snt/paquets/)

## 5.1. Découper un message
 <div class="methode" markdown="1">
### **Manipulation :**

a. Ouvrir la simulation.  
b. Saisir un message de votre choix.  
c. Choisir une taille de paquet permettant de découper le message en plusieurs morceaux.  
d. Lancer l'envoi et observer les différentes étapes.
</div>

### **Questions :**

18) Pourquoi le message est-il découpé en plusieurs paquets ?  
19) Que contient chaque paquet ?  
20) Que deviennent les données à leur arrivée sur l'ordinateur destinataire ?  
21) Pourquoi faut-il pouvoir remettre les paquets dans le bon ordre ?  

## 5.2. Comprendre les protocoles IP et TCP

Dans la simulation, observer l'encapsulation des données.

### **Questions :**

22) Quelles informations sont ajoutées par le protocole IP ?  
23) Quel est le rôle de l'en-tête TCP ?  
24) Quel protocole permet d'acheminer les paquets vers leur destination ?  
25) Quel protocole permet de retrouver les données dans le bon ordre et de détecter les pertes ?  

## 5.3. Simuler une perte de paquet
 <div class="methode" markdown="1">
### **Manipulation :**

a. Activer l'option permettant de simuler une perte de paquet.  
b. Lancer un nouvel envoi.  
c. Observer ce qui se passe lorsqu'un paquet est perdu.  
d. Observer le comportement du protocole TCP.
</div>

### **Questions :**

26) Que se passe-t-il lorsqu'un paquet est perdu ?  
27) Comment l'émetteur peut-il savoir que les données n'ont pas été reçues correctement ?  
28) Que fait TCP pour permettre au destinataire de reconstruire le message ?  
29) Pourquoi TCP permet-il une transmission fiable même si certains paquets sont perdus ?  


### **Question finale :**

Un ordinateur souhaite envoyer une photographie à un autre ordinateur situé à l'autre bout du monde.

Expliquer en quelques phrases comment les protocoles IP et TCP permettent de transmettre cette photographie à son destinataire.
