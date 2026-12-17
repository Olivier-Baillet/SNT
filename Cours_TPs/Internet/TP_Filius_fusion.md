<link rel="stylesheet" href="../../css/bordure.css">

# Module Internet — Simulation d'un réseau avec Filius

Comment des ordinateurs peuvent-ils communiquer entre eux ? Suffit-il de les relier par un câble ? Que se passe-t-il lorsqu'une liaison entre deux routeurs tombe en panne ?

Nous allons construire progressivement un réseau informatique à l'aide du simulateur de réseau **Filius**.

- [Télécharger Filius](https://www.lernsoftware-filius.de/Herunterladen) (le logiciel existe en français).
- [Accéder à Filius en ligne](https://mulotyannick.forge.apps.education.fr/filius-web/) si cette version est accessible depuis votre poste.

<div class="rappel" markdown="1">

**Travail à rendre**

Vous pouvez travailler à plusieurs, mais chaque élève doit comprendre les manipulations et produire un compte-rendu personnel.

Répondez aux questions numérotées et joignez uniquement les captures demandées. Sous chaque capture de commande, expliquez en une phrase ce que le résultat permet de vérifier.

Sous Windows, le raccourci `Windows + Maj + S` permet de réaliser une capture d'écran.

</div>

## 1. Avant de commencer

### Les équipements d'un réseau

| Équipement | Rôle |
| :--- | :--- |
| Ordinateur | Envoie et reçoit des données. |
| Switch (commutateur) | Relie des machines d'un réseau local et achemine les données vers le bon port. |
| Routeur | Permet aux paquets de passer d'un réseau à un autre. |
| Câble réseau (Ethernet) | Relie physiquement les équipements entre eux. |

### Adresse IP et masque de réseau

Une **adresse IP** permet d'identifier une interface réseau (par exemple, la connexion réseau d'un ordinateur).

Dans Filius, nous devons également renseigner un **masque de réseau**, qui permet de déterminer si deux adresses appartiennent au même réseau.

**Dans tout ce TP, nous utilisons le masque `255.255.255.0`, sans jamais le modifier.** On peut aussi le noter `/24`.

<table style="border-collapse:collapse; text-align:center; width:100%;">
  <tr><th colspan="3" style="background:#e8f2ff;color:#174e85;">Réseau</th><th style="background:#eaf7ee;color:#176540;">Machine</th></tr>
  <tr style="font-size:1.35em;font-family:monospace;"><td>192</td><td>168</td><td>1</td><td style="background:#eaf7ee;color:#176540;">12</td></tr>
  <tr><td colspan="3" style="color:#174e85;background:#e8f2ff;">Commune aux interfaces du réseau</td><td style="color:#176540;background:#eaf7ee;">Unique dans ce réseau</td></tr>
</table>

| Adresse IP | Réseau |
| :--- | :--- |
| 192.168.**1**.12 | Réseau A |
| 192.168.**1**.25 | Réseau A |
| 192.168.**2**.12 | Réseau B |

<div class="rappel" markdown="1">

**À retenir pour ce TP :**

- Les trois premiers nombres doivent être identiques pour les machines appartenant au même réseau.
- Le dernier nombre, compris entre 1 et 254, doit être différent pour chaque interface du réseau.
- Dans Filius, ne modifiez pas le masque `255.255.255.0`.

</div>

### Les deux modes de Filius

| Mode conception — marteau | Mode simulation — lecture (triangle vert) |
| :--- | :--- |
| Placer les équipements. | Allumer et ouvrir les machines simulées. |
| Relier les équipements avec des câbles. | Installer et utiliser des logiciels. |
| Configurer les adresses IP et les passerelles. | Vérifier le fonctionnement du réseau. |

Pour modifier votre réseau, revenez toujours en mode conception. Pour tester une communication, passez en mode simulation.

---

## Mission I — Construire un premier réseau local

**Objectif :** apprendre à construire un réseau et vérifier que les machines peuvent communiquer.

<div class="methode" markdown="1">
### Étape 1 — Placer et relier les équipements

1. Lancez Filius et créez une nouvelle simulation.
2. Sélectionnez le **mode conception** (marteau).
3. Dans la liste des équipements, sélectionnez un ordinateur et placez-le dans la zone de travail. Répétez cette opération pour obtenir quatre ordinateurs.
4. Ajoutez un switch au centre.
5. Sélectionnez l'outil **Câble** (ou câble de connexion). Cliquez d'abord sur un ordinateur, puis sur le switch pour les relier. Recommencez pour les trois autres ordinateurs.
<\div>

![Réseau local : quatre ordinateurs reliés à un switch](Images/01-reseau-local.png)

### Étape 2 — Donner une adresse IP à chaque machine

En restant en mode conception, cliquez sur le premier ordinateur pour afficher sa configuration (double-cliquez si nécessaire).

<div class="methode" markdown="1">
- Dans le champ **Adresse IP**, saisissez `192.168.1.1`.
- Dans le champ **Masque**, vérifiez la valeur `255.255.255.0`.
- Laissez le champ **Passerelle** vide.
- Désactivez : Adressage automatique par serveur DHCP (si elle est activée).
- Activer : Utiliser l'adresse IP comme nom

Configurez les autres machines à l'aide du tableau suivant. Renommez le switch « Switch A » depuis sa configuration.

| Machine | Adresse IP | Masque | Passerelle |
| :--- | :--- | :--- | :--- |
| M1 | 192.168.1.1 | 255.255.255.0 | Vide |
| M2 | 192.168.1.2 | 255.255.255.0 | Vide |
| M3 | 192.168.1.3 | 255.255.255.0 | Vide |
| M4 | 192.168.1.4 | 255.255.255.0 | Vide |

</div>

*En cas de difficulté, consultez cette [capture de l'interface de configuration d'une machine](https://glassus.github.io/premiere_nsi/T3_Architecture_materielle/3.3_Architecture_reseau/data/f4.png). Les adresses de l'exemple sont différentes : utilisez celles de votre tableau.*

**Q1.** Pourquoi M1 et M4 appartiennent-elles au même réseau ? Justifiez en comparant leurs adresses IP.

### Étape 3 — Installer la ligne de commande et vérifier les adresses

Pour effectuer des tests, vous devez installer le logiciel **Ligne de commande** sur une machine simulée.

<div class="methode" markdown="1">

**Installer la ligne de commande dans Filius**

1. Cliquez sur le triangle vert pour passer en mode simulation.
2. Double-cliquez sur l'ordinateur M1 pour ouvrir son bureau.
3. Cliquez sur **Installation de logiciels**.
4. Dans la liste des logiciels disponibles, sélectionnez **Ligne de commande**, ajoutez-la à la liste des logiciels à installer et validez l'installation.
5. Ouvrez l'icône « Ligne de commande » qui apparaît sur le bureau.
6. Saisissez la commande et appuyez sur Entrée.

Il sera nécessaire d'installer ce logiciel sur chaque ordinateur depuis lequel vous souhaitez lancer une commande. Les ordinateurs destinataires n'en ont pas besoin pour répondre au ping.


Sur M1, saisissez :

```text
ipconfig
```

Cette commande affiche la configuration réseau de la machine **sur laquelle elle est exécutée**.

</div>

**Q2.** Vérifiez que l'adresse affichée correspond à celle de M1 dans le tableau. Relevez l'adresse IPv4 et le masque affichés.

### Étape 4 — Vérifier que les machines communiquent

La commande `ping` permet de vérifier si une machine répond à des requêtes envoyées par une autre machine.

<div class="methode" markdown="1">
Depuis **M1**, ouvrez la ligne de commande et tapez :

```text
ping 192.168.1.4
```

</div>
L'adresse qui suit le mot `ping` est toujours celle de la machine **destinataire**. Ici, il s'agit de M4.


<div class="attention" markdown="1">
**Interpréter le résultat d'un ping**

Exemple simplifié d'un résultat réussi :

```text
Paquets envoyés : 4
Paquets reçus   : 4
Paquets perdus  : 0
```

Pour déterminer si la communication fonctionne, comparez le nombre de paquets envoyés et reçus et vérifiez le nombre de paquets perdus. Un délai d'attente dépassé ou un message de destination inaccessible indique un échec du test.

[Voir un exemple de résultat dans Filius](https://glassus.github.io/premiere_nsi/T3_Architecture_materielle/3.3_Architecture_reseau/data/ft1.png).

</div>

**Q3.** Combien de paquets ont été envoyés, reçus et perdus ? M1 a-t-elle réussi à communiquer avec M4 ? Justifiez avec les résultats obtenus.

Enregistrez votre simulation sous le nom `mission1.fls`.

<div class="rappel" markdown="1">

**Captures à joindre :** le schéma du réseau, le résultat de `ipconfig` et le résultat du `ping` de M1 vers M4.

</div>

---

## Mission II — Faire communiquer deux réseaux

**Objectif :** découvrir pourquoi un routeur et des passerelles sont nécessaires pour communiquer entre des réseaux différents.

### Étape 1 — Ajouter un deuxième réseau local

Conservez le réseau de la mission précédente. Enregistrez-en une copie sous le nom `mission2.fls` et repassez en mode conception.

<div class="methode" markdown="1">
1. Ajoutez deux nouveaux ordinateurs, M5 et M6.
2. Ajoutez un deuxième switch et nommez-le « Switch B ».
3. Reliez M5 et M6 au switch B. Ne reliez pas encore les deux switches.
4. Configurez les deux machines comme indiqué ci-dessous.

| Machine | Adresse IP | Masque | Passerelle |
| :--- | :--- | :--- | :--- |
| M5 | 192.168.2.1 | 255.255.255.0 | Vide |
| M6 | 192.168.2.2 | 255.255.255.0 | Vide |
</div>


![Deux réseaux locaux séparés, composés de quatre et de deux machines](Images/02-absent.png)


<div class="methode" markdown="1">
Passez en simulation. Installez la ligne de commande sur M5 et lancez depuis M5 :

```text
ping 192.168.2.2
```
</div>

**Q4.** Le ping de M5 vers M6 fonctionne-t-il ? M1 et M6 appartiennent-elles au même réseau ? Justifiez en comparant leurs adresses IP.

### Étape 2 — Relier les deux switches par un simple câble

Une première idée serait de relier directement les deux switches afin de faire communiquer tous les ordinateurs.

**Q5.** À votre avis, suffira-t-il de relier ces deux switches pour que M1 communique avec M6 ? Formulez une hypothèse avant le test.


<div class="methode" markdown="1">
Repassez en mode conception. Sélectionnez l'outil câble puis cliquez sur le switch A et le switch B pour les relier.

![Les deux switches sont reliés par un câble, mais les adresses IP sont inchangées](Images/02-cable.png)

Passez en simulation et saisissez depuis **M1** :

```text
ping 192.168.2.2
```
</div>

**Q6.** Le test confirme-t-il votre hypothèse ? Indiquez le message d'erreur ou le résultat observé.

### Étape 3 — Modifier temporairement une adresse IP

Nous allons conserver exactement les mêmes câbles et modifier uniquement l'adresse IP de M6, pour observer l'influence de son adressage.

<div class="methode" markdown="1">
1. Revenez en mode conception.
2. Dans la configuration de M6, remplacez `192.168.2.2` par `192.168.1.33`.
3. Laissez le masque inchangé et la passerelle vide.
4. Passez en simulation et lancez depuis M1 :

```text
ping 192.168.1.33
```
</div>

**Q7.** Complétez le tableau suivant et expliquez pourquoi la communication fonctionne ou non dans chacune des deux situations.

| Situation | IP de M1 | IP de M6 | Même réseau ? | Ping réussi ? |
| :--- | :--- | :--- | :--- | :--- |
| Switches reliés, avant modification | 192.168.1.1 | 192.168.2.2 | … | … |
| Switches reliés, après modification | 192.168.1.1 | 192.168.1.33 | … | … |

<div class="attention" markdown="1">

**Avant de continuer :**

- Redonnez à M6 son adresse initiale : `192.168.2.2`.
- Supprimez uniquement le câble ajouté entre les deux switches.
- Vérifiez que tous les autres câbles sont encore présents.

Nous voulons désormais conserver deux réseaux distincts et les faire communiquer.

</div>

### Étape 4 — Ajouter un routeur

Pour faire communiquer nos deux réseaux, nous allons utiliser un équipement capable d'être connecté à chacun d'eux : un **routeur**.

<div class="methode" markdown="1">
En mode conception :

1. Ajoutez un routeur entre les deux switches. Sélectionnez deux interfaces réseau lorsque Filius vous demande leur nombre. Si nécessaire, utilisez **Gérer les connexions** pour ajouter une interface.
2. Reliez le switch A à une interface du routeur.
3. Reliez le switch B à l'autre interface du routeur.

Le routeur possède désormais une connexion à chaque réseau.
</div>

![Le routeur relie les réseaux A et B et possède deux adresses IP](Images/02-router.png)

### Étape 5 — Configurer les deux interfaces du routeur

Ouvrez la configuration du routeur en mode conception. Deux onglets correspondent à ses deux interfaces réseau.


<div class="methode" markdown="1">
Vérifiez quelle interface est reliée à quel switch avant de modifier les adresses.

| Interface reliée à… | Adresse IP de l'interface | Masque |
| :--- | :--- | :--- |
| Switch A (réseau A) | 192.168.1.254 | 255.255.255.0 |
| Switch B (réseau B) | 192.168.2.254 | 255.255.255.0 |

Dans l'onglet **Général**, cochez la case **Routage automatique**. Laissez vide le champ « Passerelle » du routeur.

</div>

[Exemple de configuration du routeur dans Filius](https://glassus.github.io/premiere_nsi/T3_Architecture_materielle/3.3_Architecture_reseau/data/flsrouteur.png) — attention, les adresses de la capture ne sont pas celles de notre TP.

**Q8.** Pourquoi le routeur possède-t-il deux adresses IP, contrairement à chacun de nos ordinateurs ?

### Étape 6 — Tester le réseau avant de renseigner les passerelles

Passez en simulation. Depuis M1, exécutez de nouveau :

```text
ping 192.168.1.4
ping 192.168.2.2
```

Saisissez les commandes l'une après l'autre.

**Q9.** Complétez la colonne « Avant » du tableau ci-dessous. Le routeur suffit-il, à lui seul, à rendre possible la communication entre les deux réseaux ?

| Test | Avant : réussite / échec | Après : réussite / échec |
| :--- | :--- | :--- |
| M1 vers M4 (même réseau) | … | … |
| M1 vers M6 (réseaux différents) | … | … |

### Étape 7 — Indiquer aux ordinateurs comment sortir de leur réseau

Chaque ordinateur doit savoir à quel équipement s'adresser quand le destinataire ne se trouve pas dans son réseau local. Cet équipement est sa **passerelle par défaut**.

Dans notre simulation, la passerelle correspond à l'adresse IP de l'interface du routeur située dans le même réseau que la machine.

![Exemples de configuration des passerelles sur M1 et M6](Images/03-passerelles.png)


<div class="methode" markdown="1">
Repassez en mode conception et ouvrez successivement chaque ordinateur. Renseignez le champ **Passerelle** (ou « Gateway ») suivant les indications :

| Ordinateurs | Réseau | Passerelle |
| :--- | :--- | :--- |
| M1, M2, M3, M4 | A | 192.168.1.254 |
| M5, M6 | B | 192.168.2.254 |

[Exemple de champ « Passerelle » dans l'interface de Filius](https://glassus.github.io/premiere_nsi/T3_Architecture_materielle/3.3_Architecture_reseau/data/passerelle.png).

Il faut configurer la passerelle du destinataire **également** : M6 doit pouvoir renvoyer sa réponse vers M1.

</div>

### Étape 8 — Vérifier que la communication fonctionne

<div class="methode" markdown="1">
Repassez en mode simulation et refaites les deux commandes de l'étape 6 depuis M1. Complétez la colonne « Après » du tableau de la Q9.
</div>div>

**Q10.** Comparez les résultats avant et après la configuration des passerelles. Quel est le rôle de la passerelle dans la communication entre M1 et M6 ?

La commande `traceroute` permet de repérer les routeurs traversés pour atteindre la destination. Depuis M1, effectuez maintenant :

```text
traceroute 192.168.2.2
```

**Q11.** À partir du résultat du traceroute, identifiez l'adresse du routeur traversé et celle de la machine de destination. En vous aidant de votre schéma, indiquez le trajet complet de M1 jusqu'à M6, en incluant les switches et le routeur.

<div class="rappel" markdown="1">

**Captures à joindre :**

- Le résultat du ping avec les deux switches reliés directement, avant et après la modification de l'adresse de M6.
- Le réseau final avec le routeur.
- Le résultat du ping entre M1 et M6 après configuration des passerelles.
- Le résultat du traceroute de M1 vers M6.

</div>

Enregistrez votre simulation.

<details markdown="1">
<summary>Pour aller plus loin : ajouter un troisième réseau (facultatif)</summary>

Ajoutez un switch C et deux ordinateurs M7 et M8. Utilisez les adresses `192.168.3.1` et `192.168.3.2`, toujours avec le même masque.

En mode conception, ajoutez une troisième interface au routeur via « Gérer les connexions », reliez-y le switch C, configurez l'interface avec l'adresse `192.168.3.254` et renseignez la passerelle sur M7 et M8.

Vérifiez depuis M1 que M8 répond au ping. Conservez les réglages des deux premiers réseaux.

</details>

---

## Mission III — Observer le trajet des paquets et simuler une panne

**Objectif :** comprendre comment un réseau comportant plusieurs routeurs peut continuer à fonctionner malgré la perte d'une liaison.

[Vidéo d'aide sur la commande traceroute](https://www.youtube.com/watch?v=xyK6ThdQeR0)

### Étape 1 — Observer un réseau plus complexe

Téléchargez puis ouvrez dans Filius le fichier [snt_sim_res.fls](https://cours-snt-informatique-lycee-snt-d06fddf61a3f63a0de27fba7d2d55c.forge.apps.education.fr/asset/snt_sim_res.fls).

![Schéma du réseau fourni avec le fichier de simulation](https://cours-snt-informatique-lycee-snt-d06fddf61a3f63a0de27fba7d2d55c.forge.apps.education.fr/img/DiagRes.png)

Enregistrez une copie de travail sous le nom `mission3.fls` avant toute modification.

**Q12.** Repérez les ordinateurs M14 et M9 et notez l'adresse IP de M9. En observant le réseau, pensez-vous qu'il existe plusieurs chemins possibles pour les relier ? Justifiez à l'aide du schéma.

### Étape 2 — Identifier le chemin utilisé

<div class="methode" markdown="1">
En mode simulation, ouvrez la ligne de commande de M14 (installez-la si nécessaire).

- Envoyez un `ping` vers M9 pour vérifier que la communication fonctionne.
- Effectuez ensuite un `traceroute` vers l'adresse IP de M9.
</div>

<div class="rappel" markdown="1">

**Comment interpréter un traceroute ?**

Chaque étape de la réponse correspond normalement à une interface de routeur traversée, ou à la machine de destination. Comparez les adresses IP affichées aux adresses des interfaces présentes dans la configuration des routeurs de Filius pour retrouver leurs noms.

Le switch n'apparaît pas dans ce trajet IP : il transmet les données au sein d'un réseau local.

</div>

**Q13.** À partir du résultat du `traceroute`, relevez les adresses IP affichées dans l'ordre et retrouvez le nom des routeurs concernés. Indiquez le chemin suivi sous cette forme : M14 → routeur … → routeur … → M9. Adaptez le nombre de routeurs à votre résultat.

### Étape 3 — Simuler une panne réseau

Nous allons interrompre la connexion entre deux routeurs : **F et E**.

Avant de réaliser cette manipulation, observez le schéma de principe suivant. Il s'agit d'un exemple indépendant, et non du réseau que vous venez d'ouvrir.

![Exemple de trajet alternatif entre les routeurs après la panne d'une liaison](Images/04-routage-panne.png)

**Q14.** Si la liaison directe entre F et E disparaît, pensez-vous que M14 pourra encore communiquer avec M9 ? Formulez une hypothèse avant d'effectuer la manipulation.


<div class="methode" markdown="1">
En mode conception :

1. Repérez précisément le câble reliant les routeurs F et E.
2. Supprimez uniquement cette liaison. Selon votre version de Filius, utilisez le menu contextuel du câble ou la fenêtre **Gérer les connexions** du routeur pour retirer la connexion concernée.
3. Vérifiez visuellement que seuls les routeurs F et E ne sont plus directement reliés et que les autres câbles sont toujours présents.
</div>

<div class="attention" markdown="1">

**Attention :** ne sélectionnez pas « Supprimer tous les câbles ». Ne supprimez pas un port au hasard : identifiez d'abord le lien F–E pour éviter de modifier d'autres connexions. Si nécessaire, demandez de l'aide à votre enseignant.

</div>

### Étape 4 — Observer les conséquences

<div class="methode" markdown="1">
Retournez en mode simulation. Depuis M14 :

- effectuez de nouveau un `ping` vers M9 ;
- si le test échoue, patientez quelques secondes, puis recommencez ;
- lorsque le `ping` réussit, lancez à nouveau le `traceroute`.

Les routeurs ont besoin d'un certain temps pour actualiser leurs informations de routage. Si le test échoue toujours, vérifiez que seule la liaison F–E a été supprimée et que le routage automatique est actif sur les routeurs.
</div>

**Q15.** Complétez le tableau avec les résultats de vos tests. Si aucun chemin n'est disponible après la panne, indiquez-le.

| Observation | Avant la panne | Après la panne |
| :--- | :--- | :--- |
| Communication possible ? | … | … |
| Chemin emprunté (routeurs dans l'ordre) | … | … |
| Nombre de routeurs traversés | … | … |

**Q16.** Votre hypothèse de la Q14 était-elle correcte ? Le chemin a-t-il changé ? Expliquez comment plusieurs liaisons entre les réseaux peuvent permettre de maintenir la communication malgré une panne.

<div class="rappel" markdown="1">

**Captures à joindre**

- Le résultat du premier `traceroute` (avant la panne).
- Le résultat du second `traceroute` (après la panne) ou, si le test ne réussit pas malgré les vérifications, la preuve de l'échec.
- Le tableau comparatif de la Q15 complété.

</div>

---

## Bilan du TP

**Q17.** Pour chacune des situations suivantes, indiquez quel équipement ou mécanisme permet la communication et expliquez votre choix en une phrase.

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

## Lien avec la vie quotidienne

Une box Internet combine notamment les fonctions d'un routeur, d'un switch et d'un point d'accès Wi-Fi. Le switch et le Wi-Fi permettent de relier les appareils du domicile ; le routeur permet de relier ce réseau à d'autres réseaux, dont Internet.

<details markdown="1">
<summary>Si une commande ne fonctionne pas</summary>

- **Ping local :** vérifiez les câbles, les adresses IP, leur unicité et le masque.
- **Ping entre deux réseaux :** vérifiez aussi les adresses des interfaces du routeur et les passerelles des deux machines.
- **Après une panne :** attendez que les routeurs actualisent leurs routes, puis essayez à nouveau.

</details>

*Ressources : TP « Architecture d’un réseau » fourni par l’enseignant (captures issues de [glassus.github.io](https://glassus.github.io/)). Les schémas locaux sont des illustrations pédagogiques originales. Le fichier et le schéma de la mission III proviennent de la ressource externe indiquée dans cette mission.*
