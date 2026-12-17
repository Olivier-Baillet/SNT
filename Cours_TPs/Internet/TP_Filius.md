<link rel="stylesheet" href="../css/bordure.css">

# Module Internet — Simulation d'un réseau avec Filius

**SNT — Seconde | Durée indicative : 1 h 20**

Comment des ordinateurs arrivent-ils à communiquer entre eux, même lorsqu'ils appartiennent à des réseaux différents ? Que se passe-t-il lorsqu'une liaison tombe en panne ?

Pour répondre à ces questions, nous allons utiliser [Filius](https://www.lernsoftware-filius.de/Herunterladen), un logiciel de simulation de réseaux informatiques disponible en français.

Si le logiciel n'est pas installé sur votre ordinateur, utilisez la fiche annexe d'aide à l'installation fournie par votre enseignant.

<div class="rappel" markdown="1">

**Travail à rendre**

Vous pouvez travailler à plusieurs, mais votre compte-rendu doit être personnel. Pour chaque question, rédigez une réponse et ajoutez les captures demandées dans un traitement de texte. Numérotez vos réponses en suivant les numéros des questions.

Une capture doit être lisible et montrer le résultat de votre manipulation. Sous chaque capture de commande, ajoutez une courte phrase expliquant ce qu'elle permet de vérifier.

Sous Windows, le raccourci `Windows + Maj + S` permet de réaliser une capture d'écran.

</div>

## 1. Avant de commencer

### Les équipements d'un réseau

| Équipement | Rôle |
| :--- | :--- |
| Ordinateur | Envoie et reçoit des données. Il possède une adresse IP sur le réseau. |
| Commutateur (switch) | Relie les machines d'un même réseau local et transmet les données vers le bon port. |
| Routeur | Relie plusieurs réseaux différents. Il transmet les paquets IP en fonction de leur destination. |
| Câble réseau (Ethernet) | Relie physiquement les équipements entre eux. |

Un switch peut être comparé à une multiprise intelligente pour les communications réseau. Un routeur, quant à lui, permet de passer d'un réseau à un autre.

### Adresse IP et masque de réseau

Une adresse IPv4 identifie une interface réseau. Le **masque de réseau** permet de distinguer la partie de l'adresse qui identifie le réseau de celle qui identifie la machine ou l'interface.

Dans ce TP, nous utiliserons uniquement le masque **255.255.255.0**, aussi noté **/24**.

<table style="border-collapse:collapse; text-align:center; width:100%;">
  <tr><th colspan="3" style="background:#e8f2ff;color:#174e85;">Partie réseau</th><th style="background:#eaf7ee;color:#176540;">Partie machine</th></tr>
  <tr style="font-size:1.35em;font-family:monospace;"><td>192</td><td>168</td><td>1</td><td style="background:#eaf7ee;color:#176540;">12</td></tr>
  <tr><td colspan="3" style="color:#174e85;background:#e8f2ff;">Commune aux interfaces du réseau</td><td style="color:#176540;background:#eaf7ee;">Unique dans ce réseau</td></tr>
</table>

Ainsi, avec un masque /24, les adresses `192.168.1.12` et `192.168.1.25` appartiennent au même réseau, alors que `192.168.2.12` appartient à un autre réseau.

<div class="attention" markdown="1">

**Attention :** dans nos réseaux en /24, les trois premiers nombres doivent être identiques pour les équipements appartenant au même réseau. Le dernier nombre doit être différent pour chaque interface et compris entre 1 et 254.

Le nombre 0 est réservé à l'adresse du réseau, et 255 à la diffusion vers l'ensemble du réseau.

</div>

Pour information :

| Notation | Masque |
| :---: | :--- |
| /8 | 255.0.0.0 |
| /16 | 255.255.0.0 |
| /24 | 255.255.255.0 |

### Prendre en main Filius

| Mode conception (icône marteau) | Mode simulation (icône lecture) |
| :--- | :--- |
| Ajouter des équipements. | Installer et ouvrir des logiciels sur les machines. |
| Relier les équipements avec des câbles. | Exécuter des commandes. |
| Modifier les adresses IP et les passerelles. | Observer et tester les communications. |

Pour utiliser une commande :

1. Passez en **mode simulation**.
2. Ouvrez l'ordinateur depuis lequel vous souhaitez effectuer le test.
3. Ouvrez **Installation de logiciels**, puis installez **Ligne de commande** si elle n'est pas déjà présente.
4. Lancez **Ligne de commande**, saisissez votre commande et appuyez sur Entrée.

<div class="methode" markdown="1">

**Les trois commandes à connaître**

| Commande | Utilité |
| :--- | :--- |
| `ipconfig` | Consulter la configuration réseau de la machine utilisée. |
| `ping 192.168.1.2` | Tester si la machine d'adresse 192.168.1.2 répond à des requêtes. |
| `traceroute 192.168.1.2` | Observer les étapes du trajet (notamment les routeurs) jusqu'à la destination. |

Pour `ping` et `traceroute`, remplacez l'adresse de l'exemple par l'adresse IP de la **machine de destination**.

</div>

[Vidéo d'aide à la prise en main de Filius](https://www.youtube.com/watch?v=nzuRSOwdF5I)

---

## Mission I — Faire communiquer des machines d'un même réseau

**Objectif :** créer un réseau local et vérifier que deux machines peuvent communiquer.

### Étape 1 — Construire le réseau

En mode conception :

- Ajoutez quatre ordinateurs nommés M1, M2, M3 et M4.
- Ajoutez un switch.
- Reliez chaque ordinateur au switch à l'aide d'un câble réseau.

Votre réseau doit ressembler au schéma suivant :

![Réseau local : quatre ordinateurs reliés à un switch](images/filius/01-reseau-local.png)

### Étape 2 — Configurer les adresses IP

L'adresse IP de M1 est imposée. Choisissez des adresses IP pour les trois autres machines, en respectant les règles d'adressage présentées précédemment.

**Q1.** Complétez le tableau dans votre compte-rendu, puis configurez les quatre ordinateurs dans Filius.

| Machine | Adresse IP | Masque |
| :---: | :--- | :--- |
| M1 | 192.168.1.1 | 255.255.255.0 |
| M2 | 192.168.1. … | 255.255.255.0 |
| M3 | 192.168.1. … | 255.255.255.0 |
| M4 | 192.168.1. … | 255.255.255.0 |

Il n'est pas nécessaire de renseigner la passerelle dans cette mission.

**Q2.** Quelle partie des quatre adresses IP est commune ? Pourquoi le dernier nombre doit-il être différent ?

### Étape 3 — Vérifier les configurations

Passez en mode simulation, puis installez et ouvrez la ligne de commande sur les quatre ordinateurs.

Saisissez sur chacun :

```text
ipconfig
```

**Q3.** Vérifiez que les adresses correspondent à votre tableau. Faites une capture du résultat obtenu sur M4 et repérez son adresse IPv4.

### Étape 4 — Tester la communication

Depuis la ligne de commande de **M2**, effectuez un `ping` vers **M4**.

<div class="methode" markdown="1">

**Comment lire un ping ?**

Exemple de résultat simplifié (l'affichage réel de Filius peut être différent) :

```text
Paquets envoyés  : 4
Paquets reçus    : 4
Paquets perdus   : 0
```

Comparez les nombres de paquets envoyés, reçus et perdus pour déterminer si la communication fonctionne.

</div>

**Q4.** Recopiez la commande utilisée, puis indiquez le nombre de paquets envoyés, reçus et perdus. Les deux machines ont-elles réussi à communiquer ? Justifiez avec le résultat affiché.

<div class="rappel" markdown="1">

**Captures à joindre**

- Le schéma du réseau complet dans Filius.
- Le résultat de `ipconfig` sur M4 (Q3).
- Le résultat du `ping` de M2 vers M4 (Q4).

</div>

Enregistrez votre simulation sous le nom `mission1.fls`.

---

## Mission II — Relier plusieurs réseaux

**Objectif :** comprendre le rôle d'un routeur et d'une passerelle.

On souhaite maintenant faire communiquer six ordinateurs, répartis dans trois réseaux locaux différents.

### Étape 1 — Construire le nouveau réseau

Créez une nouvelle simulation.

1. Placez six ordinateurs (M1 à M6) et trois switches.
2. Reliez deux ordinateurs à chaque switch.
3. Ajoutez un routeur possédant trois interfaces réseau. Si nécessaire, utilisez **Gérer les connexions** pour ajouter une interface.
4. Reliez chaque switch à une interface différente du routeur.

![Trois réseaux locaux de deux machines reliés à un même routeur](images/filius/02-trois-reseaux.png)

### Étape 2 — Configurer les machines et le routeur

Chaque réseau possède sa propre partie réseau. Le routeur est connecté aux trois réseaux : il possède donc **trois adresses IP**, une par interface.

**Q5.** Complétez le tableau en choisissant les adresses des six machines, puis configurez leurs adresses IP et leurs masques. La colonne « Passerelle » sera configurée à l'étape suivante.

| Réseau | Machines | Adresse des machines | Passerelle |
| :--- | :--- | :--- | :--- |
| Réseau 1 | M1, M2 | 192.168.1. … et 192.168.1. … | 192.168.1.254 |
| Réseau 2 | M3, M4 | 192.168.2. … et 192.168.2. … | 192.168.2.254 |
| Réseau 3 | M5, M6 | 192.168.3. … et 192.168.3. … | 192.168.3.254 |

Toutes les interfaces, y compris celles du routeur, utilisent le masque `255.255.255.0`.

<div class="attention" markdown="1">

**Ne choisissez pas 254 pour une machine :** cette adresse est réservée à l'interface du routeur dans chacun des trois réseaux.

</div>

Ouvrez la configuration du routeur en mode conception. Dans l'onglet « Général », cochez **Routage automatique**. Repérez ensuite quelle interface est reliée à chaque switch et configurez-les de la manière suivante :

| Interface reliée à… | Adresse IP du routeur | Masque |
| :--- | :--- | :--- |
| Réseau 1 | 192.168.1.254 | 255.255.255.0 |
| Réseau 2 | 192.168.2.254 | 255.255.255.0 |
| Réseau 3 | 192.168.3.254 | 255.255.255.0 |

Le champ « Passerelle » du routeur peut rester vide dans cette configuration.

### Étape 3 — Tester avant de renseigner les passerelles

Passez en simulation. Installez la ligne de commande sur M1 si nécessaire.

Depuis M1, effectuez un `ping` vers M2, puis un autre vers M5.

**Q6.** Complétez la colonne « Avant » de ce tableau à partir des résultats observés.

| Test | Même réseau ? | Avant (réussite / échec) | Après (réussite / échec) |
| :--- | :--- | :--- | :--- |
| M1 vers M2 | … | … | … |
| M1 vers M5 | … | … | … |

### Étape 4 — Renseigner les passerelles

Pour communiquer avec les machines d'un autre réseau, un ordinateur doit savoir à quel équipement transmettre ses paquets. On appelle cet équipement sa **passerelle par défaut**.

Repassez en mode conception et renseignez le champ « Passerelle » (ou « Gateway ») de chaque ordinateur en utilisant l'adresse de l'interface du routeur appartenant à son réseau (voir le tableau de la Q5).

![Exemple de configuration de la passerelle d'une machine du réseau 2](images/filius/03-passerelle.png)

**Q7.** Quelle adresse devez-vous indiquer comme passerelle de M6 ? Expliquez pourquoi vous ne devez pas utiliser celle du réseau 1.

### Étape 5 — Tester à nouveau les communications

Retournez en mode simulation. Recommencez les deux tests depuis M1 et complétez la colonne « Après » du tableau.

**Q8.** Quels changements observez-vous entre les deux séries de tests ? Quel est le rôle joué par la passerelle dans la communication entre M1 et M5 ?

**Q9.** D'après le schéma, quels équipements les données doivent-elles traverser pour aller de M1 jusqu'à M5 ? Écrivez le trajet dans l'ordre.

<div class="rappel" markdown="1">

**Captures à joindre**

- Le schéma complet des trois réseaux.
- Les deux résultats des `ping` après la configuration des passerelles.
- Le tableau de la Q6 complété et les réponses aux questions.

</div>

Enregistrez votre simulation sous le nom `mission2.fls`.

---

## Mission III — Observer le trajet des paquets et simuler une panne

**Objectif :** comprendre comment un réseau comportant plusieurs routeurs peut continuer à fonctionner malgré la perte d'une liaison.

[Vidéo d'aide sur la commande traceroute](https://www.youtube.com/watch?v=xyK6ThdQeR0)

### Étape 1 — Observer un réseau plus complexe

Téléchargez puis ouvrez dans Filius le fichier [snt_sim_res.fls](https://cours-snt-informatique-lycee-snt-d06fddf61a3f63a0de27fba7d2d55c.forge.apps.education.fr/asset/snt_sim_res.fls).

![Schéma du réseau fourni avec le fichier de simulation](https://cours-snt-informatique-lycee-snt-d06fddf61a3f63a0de27fba7d2d55c.forge.apps.education.fr/img/DiagRes.png)

Enregistrez une copie de travail sous le nom `mission3.fls` avant toute modification.

**Q10.** Repérez les ordinateurs M14 et M9 et notez l'adresse IP de M9. En observant le réseau, pensez-vous qu'il existe plusieurs chemins possibles pour les relier ? Justifiez à l'aide du schéma.

### Étape 2 — Identifier le chemin utilisé

En mode simulation, ouvrez la ligne de commande de M14 (installez-la si nécessaire).

- Envoyez un `ping` vers M9 pour vérifier que la communication fonctionne.
- Effectuez ensuite un `traceroute` vers l'adresse IP de M9.

<div class="methode" markdown="1">

**Comment interpréter un traceroute ?**

Chaque étape de la réponse correspond normalement à une interface de routeur traversée, ou à la machine de destination. Comparez les adresses IP affichées aux adresses des interfaces présentes dans la configuration des routeurs de Filius pour retrouver leurs noms.

Le switch n'apparaît pas dans ce trajet IP : il transmet les données au sein d'un réseau local.

</div>

**Q11.** À partir du résultat du `traceroute`, relevez les adresses IP affichées dans l'ordre et retrouvez le nom des routeurs concernés. Indiquez le chemin suivi sous cette forme : M14 → routeur … → routeur … → M9. Adaptez le nombre de routeurs à votre résultat.

### Étape 3 — Simuler une panne réseau

Nous allons interrompre la connexion entre deux routeurs : **F et E**.

Avant de réaliser cette manipulation, observez le schéma de principe suivant. Il s'agit d'un exemple indépendant, et non du réseau que vous venez d'ouvrir.

![Exemple de trajet alternatif entre les routeurs après la panne d'une liaison](images/filius/04-routage-panne.png)

**Q12.** Si la liaison directe entre F et E disparaît, pensez-vous que M14 pourra encore communiquer avec M9 ? Formulez une hypothèse avant d'effectuer la manipulation.

En mode conception :

1. Repérez précisément le câble reliant les routeurs F et E.
2. Supprimez uniquement cette liaison. Selon votre version de Filius, utilisez le menu contextuel du câble ou la fenêtre **Gérer les connexions** du routeur pour retirer la connexion concernée.
3. Vérifiez visuellement que seuls les routeurs F et E ne sont plus directement reliés et que les autres câbles sont toujours présents.

<div class="attention" markdown="1">

**Attention :** ne sélectionnez pas « Supprimer tous les câbles ». Ne supprimez pas un port au hasard : identifiez d'abord le lien F–E pour éviter de modifier d'autres connexions. Si nécessaire, demandez de l'aide à votre enseignant.

</div>

### Étape 4 — Observer les conséquences

Retournez en mode simulation. Depuis M14 :

- effectuez de nouveau un `ping` vers M9 ;
- si le test échoue, patientez quelques secondes, puis recommencez ;
- lorsque le `ping` réussit, lancez à nouveau le `traceroute`.

Les routeurs ont besoin d'un certain temps pour actualiser leurs informations de routage. Si le test échoue toujours, vérifiez que seule la liaison F–E a été supprimée et que le routage automatique est actif sur les routeurs.

**Q13.** Complétez le tableau avec les résultats de vos tests. Si aucun chemin n'est disponible après la panne, indiquez-le.

| Observation | Avant la panne | Après la panne |
| :--- | :--- | :--- |
| Communication possible ? | … | … |
| Chemin emprunté (routeurs dans l'ordre) | … | … |
| Nombre de routeurs traversés | … | … |

**Q14.** Votre hypothèse de la Q12 était-elle correcte ? Le chemin a-t-il changé ? Expliquez comment plusieurs liaisons entre les réseaux peuvent permettre de maintenir la communication malgré une panne.

<div class="rappel" markdown="1">

**Captures à joindre**

- Le résultat du premier `traceroute` (avant la panne).
- Le résultat du second `traceroute` (après la panne) ou, si le test ne réussit pas malgré les vérifications, la preuve de l'échec.
- Le tableau comparatif de la Q13 complété.

</div>

---

## Bilan du TP

**Q15.** Pour chacune des situations suivantes, indiquez quel équipement ou mécanisme permet la communication et expliquez votre choix en une phrase.

| Situation | Équipement ou mécanisme |
| :--- | :--- |
| Deux machines d'un même réseau local veulent communiquer. | … |
| Deux machines de réseaux différents veulent communiquer. | … |
| Une liaison entre deux routeurs tombe en panne, mais un autre chemin existe. | … |

À la fin de ce TP, je dois être capable de :

- [ ] distinguer le rôle d'un switch de celui d'un routeur ;
- [ ] configurer des adresses IPv4 dans un réseau en /24 ;
- [ ] expliquer à quoi sert une passerelle ;
- [ ] utiliser `ipconfig`, `ping` et `traceroute` et interpréter leurs résultats ;
- [ ] expliquer l'intérêt de disposer de plusieurs chemins dans un réseau comme Internet.

### En cas de difficulté

| Problème rencontré | Vérifications à effectuer |
| :--- | :--- |
| Deux machines d'un même réseau ne communiquent pas. | Câbles, adresses IP uniques, trois premiers nombres identiques, masque /24. |
| Les machines d'un même réseau communiquent, mais pas celles de réseaux différents. | Passerelles des deux machines, adresses des interfaces du routeur et routage automatique. |
| Le ping indique un délai d'attente dépassé après une panne. | Vérifier les liaisons restantes, attendre la mise à jour des routes et réessayer. |

*Schémas pédagogiques des missions I et II et exemple de panne : illustrations originales réalisées pour ce TP. Le fichier et le schéma du réseau de la mission III proviennent de la ressource externe indiquée dans cette mission.*
