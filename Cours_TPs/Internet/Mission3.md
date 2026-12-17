# Mission III — Observer le trajet des paquets et simuler une panne

**Objectif :** comprendre comment un réseau comportant plusieurs routeurs peut continuer à fonctionner malgré la perte d'une liaison.

## Étape 1 — Observer un réseau plus complexe

Téléchargez puis ouvrez dans Filius le fichier [snt_sim_res.fls](https://cours-snt-informatique-lycee-snt-d06fddf61a3f63a0de27fba7d2d55c.forge.apps.education.fr/asset/snt_sim_res.fls).

![Schéma du réseau fourni avec le fichier de simulation](https://cours-snt-informatique-lycee-snt-d06fddf61a3f63a0de27fba7d2d55c.forge.apps.education.fr/img/DiagRes.png)

Enregistrez une copie de travail sous le nom `mission3.fls` avant toute modification.

**Q12.** Repérez les ordinateurs M14 et M9 et notez l'adresse IP de M9. En observant le réseau, pensez-vous qu'il existe plusieurs chemins possibles pour les relier ? Justifiez à l'aide du schéma.

## Étape 2 — Identifier le chemin utilisé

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

## Étape 3 — Simuler une panne réseau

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

## Étape 4 — Observer les conséquences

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
