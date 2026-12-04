<script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
<link rel="stylesheet" href="../../../css/bordure.css">

# Activité I :

Dix élèves, possédant tous et toutes un ordinateur, se retrouvent pour jouer à un jeu vidéo en réseau, en connectant leurs ordinateurs les uns aux autres avec des câbles. Leurs contraintes sont :

- utiliser le moins de câbles possibles ;
- si un câble est coupé par accident, les ordinateurs peuvent toujours communiquer ensemble ;
- si un ordinateur cesse de fonctionner, les autres ordinateurs peuvent
toujours communiquer ensemble ;
- aucun joueur ou joueuse ne peut tricher en bloquant, en écoutant ou
en modifiant les communications qui passent par son ordinateur.

Dans toute la suite, on représente le réseau par un graphe, où les sommets sont les ordinateurs, et les arêtes les câbles.
On étudie différentes manières de connecter les ordinateurs entre eux.

### Questions

Dans chacun des cas, on répondra aux questions suivantes.  
1. Représenter cette configuration par un graphe.
2.  Combien de câbles sont nécessaires ?
3. Si un câble ou un ordinateur cesse de fonctionner, les autres ordinateurs peuvent-ils continuer à communiquer ?
4. Un ordinateur peut-il bloquer, espionner ou modifier les communications entre les autres ordinateurs ?

<div class="methode" markdown="1">
    
A. **Réseau centré :** un ordinateur au centre est connecté par un câble à chacun des autres.
    
B. **Réseau décentralisé :** un ordinateur est au centre, et trois ordinateurs sont connectés à lui. Deux autres ordinateurs sont connectés à chacun de ces trois ordinateurs.

C. **Graphe complet :** chaque ordinateur est relié par un câble à chacun des autres ordinateurs.

D. **Réseau distribué :** les ordinateurs sont placés au hasard dans la salle, et chacun est directement relié à trois ordinateurs parmi les plus proches.

</div>
    
## Partie 2 – Comprendre la circulation des données

Les joueurs souhaitent maintenant échanger des messages pendant leur partie.

Lorsqu'un joueur envoie une information à un autre, celle-ci peut passer par plusieurs ordinateurs avant d'atteindre son destinataire.

### Questions

1. Dans un réseau, les informations circulent-elles nécessairement directement entre l'émetteur et le destinataire ?
2. À l'aide d'un graphe, représenter deux chemins possibles pour transmettre un message de l'ordinateur A à l'ordinateur F.
3. Pourquoi est-il intéressant de disposer de plusieurs chemins pour transmettre une information ?
4. Que peut-il se passer si un ordinateur intermédiaire cesse de fonctionner ?

## Partie 3 – Protéger les communications

Un des joueurs souhaite tricher. Il cherche à intercepter les messages échangés entre les autres joueurs.

Il existe plusieurs risques :
- L'écoute des communications ;
- La modification des messages ;
- Le blocage de la transmission des informations.

### Questions

1. Dans quelles architectures étudiées dans l'activité I un ordinateur peut-il avoir un rôle particulièrement important dans la circulation des informations ?
2. Pourquoi un réseau décentralisé ou distribué peut-il limiter certains risques ?
3. Est-ce qu'un réseau possédant plusieurs chemins de communication garantit que les messages sont confidentiels ?
4. Quelles solutions informatiques peut-on utiliser pour empêcher un joueur de lire ou de modifier les messages échangés ?

## Partie 4 – Concevoir le réseau idéal

Les dix joueurs décident finalement de concevoir eux-mêmes leur réseau.

### Mission

Proposer une architecture de réseau permettant de respecter au mieux les contraintes suivantes :

- Utiliser un nombre raisonnable de câbles.
- Permettre aux ordinateurs de communiquer même si un câble est coupé.
- Permettre aux ordinateurs de communiquer même si l'un d'eux tombe en panne.
- Limiter les risques d'interception ou de modification des communications.

Vous devrez :

1. Dessiner votre réseau sous forme de graphe.
2. Indiquer le nombre de câbles utilisés.
3. Justifier vos choix.
4. Expliquer les éventuelles limites de votre solution.
