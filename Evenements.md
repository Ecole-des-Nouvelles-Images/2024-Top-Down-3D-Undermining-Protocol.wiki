# Cycle de Jeu

![shema](https://github.com/Ecole-des-Nouvelles-Images/Top-Down-3D-Tech-Titans/assets/62503473/016babec-9d6e-424b-87e6-1c8d35c1470f)

# Les Événements


Plusieurs événements portent atteinte au bon fonctionnement du submersible. Certains sont associés à des modules, comme l’oxygène ou la pression, d'autres à des évènements extérieurs comme les attaques de monstres ou les courants marins.

Les modules changent de place à chaque nouvelle partie et se trouvent donc à différents emplacements.

## LES ÉVÉNEMENTS DE NAVIGATION : 

Regroupant tous les événements présents dans chacune des phases de jeu, le forage ou l’extraction, ces évènements constituent le quotidien du gameplay.

Ils doivent se résoudre seul ou a plusieurs, souvent dans une limite de temps.

### Le niveau d’oxygène : 

- 1 à 2 Joueurs, 5s de déplacement, 30s de rechargement par bombonnes, 2 minutes d'air par bombonnes, module d'oxygène et de réservoir d'oxygène.

Manuellement, un joueur doit ajuster le niveau d’oxygène sur le module d’oxygène. Si le niveau n’est pas ajusté, les joueurs commencent à être ralenti et meurent au bout d’un certain temps. 

Il y a deux grosses bouteilles d’oxygène pour tout le submersible, pour ajuster le niveau d’oxygène, il faudra enlever l’une après l’autre les bouteilles, les amener jusqu’au réservoir d’oxygène, et les remplir en maintenant un bouton, puis les ramener au module d'oxygène. 

Les joueurs peuvent lâcher les bouteilles d’oxygène à n’importe quel moment, mais cela ralentit les joueurs et crée un obstacle en plus. Une fois la bouteille remplie, il faudra retourner la déposer dans la station du niveau d’oxygène.

Les joueurs sont ralenties sans oxygènes et ne peuvent pas survivre plus de 1 min sans air (sans que le module d'oxygène ne soit remplie).

### Le niveau de pression :

- 1 à 2 Joueurs, se dérègle continuellement, commence à causer des brèches à partir d'une minute, module de pression.

Manuellement, un joueur doit ajuster le niveau du module de pression. Si le niveau n’est pas ajusté, cela causera des brèches. Pour ajuster le niveau de pression, en fonction de si le joueur tire à droite (D par exemple) ou gauche (Q par exemple), le levier va se tourner. Le but est de garder le levier au centre.
S’il lâche le levier, il se dérègle petit à petit vers la droite ou la gauche aléatoirement, remettre le levier au centre prend en moyenne 15s seul, 5s à deux.

### Les brèches : 

- 1 à 4 Joueurs, est active tant qu'elle n'est pas réparée(5s), emplacement de la brèche (mur gauche, droit ou arrière).

Certaines brèches (choisies aléatoirement en fonction de la cause) peuvent faire valser les personnages en ragdoll et fait trembler la caméra pour s’annoncer, apporter du feedback aux joueurs et générer des situations hasardeuses.

Elles sont causées par une pression trop élevée ou un impact (attaque de créature, récifs, mines, pression…). Elles doivent être réparées. Réparer une brèche prend environ 5 secondes, et le joueur doit rester appuyer sur le bouton. Si le joueur lâche le bouton de réparation, le niveau de répartition reste le même pour être repris, mais la brèche n’est pas colmatée.

Tant que les brèches perdurent, le niveau d'eau augmente, la vitesse d'inondation dépend du nombre de brèches actives. L'inondation du submersible cause le game over pour les joueurs.

_EN SURSIS_

_Une brèche peut aussi être causée par un monstre, auquel cas les joueurs doivent d'abord saisir la hache et faire fuir le tentacule, puis colmaté la brèche. La tentacule est un ennemi qui peut attraper et tuer les joueurs en les entraînant en dehors du submersible._

### L’eau : 

- 1 à 4 Joueurs, 2 minutes / le nombre de brèches activent, module des écoutilles.

L’eau est un élément causé par des brèches. Elle peut remplir l’intégralité du submersible, et les joueurs sont ralentis à l’intérieur. Elle peut être évacuée par des écoutilles. Pour utiliser les écoutilles, il faut maintenir un bouton appuyé.

Si l'eau n'est pas évacué rapidement, elle cause une inondation du submersible et le game over.

Évacuer l'eau fait baisser significativement le niveau d'oxygène en fonction du montant d'eau évacué

### Générateur :

- 1 à 2 Joueurs, 5s de déplacement, 5s de relancement, 45s de rechargement par bombonne, Le générateur s'éteint spontanément selon certaines conditions, module du générateur et de réservoir d’énergie.

Manuellement, les joueurs doivent recharger les piles du module générateur en faisant un allez retour, si le générateur s'éteint, les systèmes ne sont plus opérationnels jusqu’à ce qu’il soit opérationnel(Écran de contrôle, la navigation, le niveau d’oxygène et la lumière (il n’y aura que des petites lumières rouges)). Lorsque tout les systèmes sont allumés, le deuxième joueur doit tirer le levier afin de valider le re-lancement du générateur.

Lorsque le générateur est éteint, les brèches de collision et de monstres ne peuvent plus arriver jusqu’à son re-lancement (puisque le submersible ne bouge plus et n’émet plus de lumière).





### Lance-torpille : 

- 2 à 4 Joueurs, 1 Tireur, et 1 à 3 Porteurs (5s), module des torpilles et du canon, uniquement utilisable contre les monstres.

Le lance torpille est un élément essentiel de défense contre les créatures sous-marines et les forces maléfiques de l’Imperatorium. Un ou plusieurs joueurs doivent prendre dans le dépôt une torpille pour aller la charger dans le lance-torpille. Un joueur doit ensuite interagir avec l’écran du lance torpille qui s'allume, indiquant qu’une interaction est possible. Il devra exécuter un QTE pour désactiver la sécurité, et enfin appuyer sur un bouton pour confirmer le lancer de la torpille. La torpille touchera forcément sa cible. Si le joueur rate le QTE, il a la possibilité de recommencer.

## LES ÉVÉNEMENT  DE FORAGE : 

Les évènements unique à la première phase, le forage.

### La foreuse : 

- 1 Joueur qui contrôle la foreuse, puis la pince, table centrale.

L’objectif principal, un joueur doit déplacer le bras et forer autour du minerai sur l’interface principale, il doit ensuite récupérer à l’aide de la pince.

Si le joueur fore trop rapidement (il appuie trop longtemps sur l’input de forage), ou qu’il fore le minerai trop directement, le bras s’enraye.

### L’enrayement :

- 1 Joueur, module de la foreuse (?).

Un joueur doit exécuter divers input afin de réparer le bras et de continuer la mission principale.










## LES ÉVÉNEMENTS  DE REMONTER: 

Les événements uniques à la phase de remonter.

### Navigation :

- 1 Joueur, table centrale, toute la durée de la phase de remontée.

Un joueur, le pilote doit diriger le vaisseau dans sa remontée, il à accès à l'angle, l’accélération et au freinage du submersible, il peut quitter son poste mais laisse dans ce cas le vaisseau voguer à la merci des courants de sa direction et de sa vitesse.

Ce joueur doit faire remonter le vaisseau à la surface, en manœuvrant autour de récifs, de mines et de courants marins.


### Boosters :

_EN SURSIS_

_- 1 Joueur différent du pilote, module des Boosters, un booster reste actif 5s maximum_

_Les boosters sont un élément essentiel à prendre en compte lors de l'ascension après avoir miné les ressources. Il y a deux boosters dans le vaisseau, ils sont affichés par une jauge au-dessus de leurs boutons respectifs._

_Les boosters permettent de remonter plus rapidement lorsqu’ils sont activés, offrant davantage de vitesse au pilote mais moins de manœuvrabilité. Activé un booster peut permettre de semer les monstres et de les dégager des brèches, percuter un récif à grande vitesse endommage considérablement le vaisseau et enverra tous les joueurs valser._

_Recharger un booster nécessite l’action d’un joueur sur le bouton correspondant(5s), un booster doit être rechargé d’une traite, sans interruptions._
