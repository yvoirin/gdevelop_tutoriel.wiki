# Les bases de la programmation

## Les variables

Dans tout jeu (et tout programme), il y a des variables. Ce sont des espaces dans la mémoire permettant de conserver une information dans le temps.
On utilise des variables pour conserver des états ou encore la valeur d'un paramètre. 

GDevelop utilise le même principe. Effectivement dans un jeu, on a besoin de variables, notamment pour conserver le nombre de coups joués, le nombre de vie d'un personnage, le nombre de fois qu'un élément est touché, ...

Les variables peuvent être globale (liées au jeu) ou locale (liées à un objet). Par exemple, le nombre de tentatives dans un jeu pourrait être une variable globale, car elle est utile dans l'ensemble du jeu. Tandis que le nombre de fois que le personnage a été touché pourrait être une variable de l'objet. C'est une variable que l'on consultera uniquement quand on travaille sur le personnage.

### Déclarons une variable globale


Les variables globales peuvent être au niveau du jeu ou au niveau de la scène. On va utiliser une variable pour la scène.

Déclarons une variable globale pour la scène (myscore). On va l'initialiser à 0 au début de la scène (on utilisera la condition : At the beginning of the scene).

[[/images/gdevelop-pgm-variable-begin-scene.png|width=200px|frame]]

On va choisir Value of a scene variable (utiliser le bon nom de variable et initialiser à 0). La variable myscore sera donc à 0 au début du jeu.

[[/images/gdevelop-pgm-variable-scene-init.png|width=200px|frame]]

Ensuite on fera en sorte de changer cette variable uniquement quand on va cliquer sur le personnage. On va utiliser le code de l'interaction permettant de faire disparaître le personnage quand on clique dessus. On va simplement ajouter une action qui va augmenter de 1 la variable myscore.

On utilise la même instruction qu'avant, simplement on sélectionne + (add)

[[/images/gdevelop-pgm-variable-scene-add.png|width=200px|frame]]

On a un principe de compteur. Dès que l'on clique sur le personnage, on augmente de 1 une variable.

Tout est interne à l'ordinateur. En utilisant le debugger, on voit effectivement que la variable a augmenté.

[[/images/gdevelop-pgm-variable-scene-debugger.png|width=200px|frame]]

Si on souhaite visualiser le résultat dans la scène, on doit mettre en place un élément graphique (de type UI - User Interface).

Pour ce faire, on va ajouter une couche UI dans la scène.

[[/images/gdevelop-pgm-variable-scene-add-layer.png|width=200px|frame]]

On va simplement renommer la couche en UI.

[[/images/gdevelop-pgm-variable-scene-add-layer-with-name-ui.png|width=200px|frame]]

On va déclarer un nouvel objet de type TEXT permettant d'afficher le contenu de la variable myscore.

[[/images/gdevelop-pgm-variable-scene-add-text-element.png|width=200px|frame]]

On va créer l'élément graphique Score (de type TEXT).

[[/images/gdevelop-pgm-variable-scene-set-text-element.png|width=200px|frame]]

On va créer l'élément graphique Score (de type TEXT).

[[/images/gdevelop-pgm-variable-scene-set-text-element.png|width=200px|frame]]

Ensuite on peut simplement glisser et déposer l'objet dans la scène. Il faudra s'assurer qu'il est bien dans la couche UI.

[[/images/gdevelop-pgm-variable-scene-set-text-element-in-UI-layer.png|width=200px|frame]]

Il faudra simplement ajouter des instructions dans le programme pour dire d'affiche le contenu de la variable dans cet élément.
Attention l'élément affiche un texte donc on doit convertir la valeur numérique. Ceci donne l'instruction suivante : ToString(Variable(myscore))

[[/images/gdevelop-pgm-variable-scene-change-text-element.png|width=200px|frame]]

On pourra appeler ce code à chaque fois que l'on modifie la variable.

[[/images/gdevelop-pgm-variable-scene-finale-step.png|width=200px|frame]]

Testez et vérifiez que tout fonctionne.

### Déclarons une variable locale

Ici, on souhaite attacher une variable à un objet. Déclarons une variable HIT qui comptera le nombre de fois que l'on touche un objet.
Le principe est similaire à la section précédent sauf que la variable est déclarée pour l'objet uniquement.

[[/images/gdevelop-pgm-variable-object-add.png|width=200px|frame]]

On va simplement changer l'action. Quand je clique sur le personnage, je vais ajouter 1 à la variable HIT.

[[/images/gdevelop-pgm-variable-object-modify.png|width=200px|frame]]

On veut maintenant afficher le contenu de la variable HIT de l'objet. On va donc rechercher l'objet et sa variable (cela se traduit par ToString(ElfFemale.Variable(hit))).

[[/images/gdevelop-pgm-variable-object-display.png|width=200px|frame]]

On retrouve le même résultat qu'avant sauf que maintenant on a une variable associée avec un objet.

Testez et vérifiez que tout fonctionne.

##  Les conditions

On a déjà vu dans GDevelop que les conditions sont utilisées dans l'interaction. Quand je veux qu'une action se réalise uniquement quand une condition est vérifiée (ex: détruire le personnage quand je clique dessus).

Les conditions sont des tests bouléens, autrement dit je peux avoir VRAI ou FAUX. La condition est vérifiée ou elle n'est pas vérifiée. On peut aussi avoir une combinaison de conditions qui doivent toutes être VRAIES pour que le test passe. En informatique, cela consiste à réaliser un ET (ou AND) afin d'être certain que l'ensemble des conditions soient vraies. Si on souhaite qu'une seule des conditions soit vérifiée pour que le test passe, alors on peut utiliser un OU (ou OR).

Dans GDevelop les conditions sont présentes dans la section des Événements. On élabore les conditions et on définit l'action qui sera réalisée.

### Mettre en place une simple condition

Si on souhaite mettre en place son propre test, on doit définir la condition. Par exemple, on souhaite compter le nombre de fois que le personnage est touché, et quand on arriver à 5, on le fait disparaître.

Actuellement on fait disparaître le personnage dès le premier coup. On va simplement vérifier la valeur de la variable HIT.

On va cliquer sur ajouter Add condition dans la section des événements. On choisit l'objet Elffemale, on veut vérifier si HIT = 5.

[[/images/gdevelop-pgm-condition-simple.png|width=200px|frame]]

Dans le cas où HIT = 5, on va détruire l'objet.

[[/images/gdevelop-pgm-condition-simple-action.png|width=200px|frame]]

Testez et vérifiez que tout fonctionne.

## Les boucles

Les boucles sont utiles quand on souhaite répéter des instructions. À la place d'écrire plusieurs fois les mêmes instructions, on déclare simplement une boucle pour dire combien de fois on souhaite faire cette instruction.

Les boucles sont présentes tout le temps en informatique. Elles réduisent le nombre de lignes de code, toutefois il faut bien faire attention à bien les définir. Il peut parfois y avoir des boucles infinies, donc sans fin. En général, on va définir un nombre d'itérations (ou nombre de tours).

Une fois la boucle finie, le programme passe à l'instruction suivante.

Dans GDevelop, il est possible de mettre en place des boucles, notamment si on souhaite affecter des opérations sur tous les éléments de la scène. On ne va pas écrire l'opération pour chaque élément, mais tout simplement parcourir tous les éléments et appliquer l'opération.

### Mettre en place une simple boucle

Pour effectuer une opération plusieurs fois, on va définir un événement REPEAT (ex: 5 fois). On va simplement augmenter de 1 la variable HIT 5 fois dès le personnage sera cliqué.

On va donc créer un événement (de type REPEAT).

[[/images/gdevelop-pgm-loop-simple.png|width=200px|frame]]

On définira 5 répétitions ou itérations. De plus, on souhaite déclencher la boucle quand on a cliqué sur le personnage. Il faut donc imbriquer les événements, car ils sont liés (voyez la flèche).

[[/images/gdevelop-pgm-loop-simple-subevent.png|width=200px|frame]]

On va ensuite définir ce qui va être répété. On souhaite changer le contenu de la variable et l'afficher.

[[/images/gdevelop-pgm-loop-simple-subevent-action.png|width=200px|frame]]

Le résultat fera en sorte que lors d'un clic sur le personnage, l'afficheur va afficher 4 (il compte trop vite pour qu'on voit défiler les chiffres).

Testez et vérifiez que tout fonctionne.

### Mettre en place une boucle sur des éléments

On peut aussi effectuer des boucles sur des éléments présents dans la scène. Par exemple, si je souhaite compter les objets présents de type personnage dans la scène, je peux utiliser une boucle.

Je dois mettre en place une boucle (un événement) sur des objets et pour chaque itération j'augmente de 1 le contenu d'une variable globale (voir comment déclarer une variable).

[[/images/gdevelop-pgm-loop-object.png|width=200px|frame]]

Je dois ensuite choisir sur quel objet je veux effectuer ma boucle. Et surtout ajoutez la condition Trigger once, pour éviter que la boucle soit sans fin.

[[/images/gdevelop-pgm-loop-object-example-count.png|width=200px|frame]]

Le programme va compter les éléments présents dans a scène.

[[/images/gdevelop-pgm-loop-object-example-count-resu.png|width=200px|frame]]

Testez et vérifiez que tout fonctionne.

## Les fonctions

Les fonctions sont très pratiques en informatique, car elles permettent de déclarer un bloc d'instructions et de l'utiliser quand on le veut. Par exemple, si je dois calculer la distance euclidienne entre 2 points, je ne vais pas déclarer l'opération à chaque fois que j'en ai besoin. Je vais plutôt déclarer une fonction (avec  un nom, ex.: distance) dans laquelle je vais exprimer la formule de la distance. À chaque fois que je vais avoir besoin de calculer la distance, je vais appeler ma fonction distance.

En général, un bon programme est découpé en fonctions, ce qui permet de disposer de blocs d'instructions avec des tâches particulières.

Dans GDevelop, on peut déclarer des fonctions ou même utiliser des fonctions déjà développées. Ceci permet de développer plus vite un jeu.

### Déclarer une simple fonction

Pour déclarer une simple fonction dans GDevelop, il faut créer une extension. Par exemple, inventons une fonction qui affichera COUCOU dans un élément TEXTE.

On doit déclarer une nouvelle fonction.

[[/images/gdevelop-pgm-function-add.png|width=200px|frame]]

On doit ajouter une nouvelle fonction.

[[/images/gdevelop-pgm-function-add-new-function.png|width=200px|frame]]

On va choisir une nouvelle action.

[[/images/gdevelop-pgm-function-add-new-function-action.png|width=200px|frame]]

On doit ajouter un paramètre (disons un élément TEXT). Il s'agit de définir ce que la fonction prendra en entrée (on a changé le nom de la fonction pour displaycoucou). Il s'agit d'un objet de type TEXT avec le nom textobject.

[[/images/gdevelop-pgm-function-add-new-function-parameters.png|width=200px|frame]]

On va simplement dire d'afficher COUCOU sur l'objet en entrée de la fonction.

[[/images/gdevelop-pgm-function-add-new-function-actions.png|width=200px|frame]]

Assurez-vous d'avoir les 2 éléments suivants.

[[/images/gdevelop-pgm-function-add-new-function-config.png|width=200px|frame]]

Normalement quand vous allez voir dans la liste des fonctions associées avec un objet de type TEXT, vous allez voir votre fonction.

[[/images/gdevelop-pgm-function-add-new-function-resu.png|width=200px|frame]]

Vous pourrez maintenant appeler directement votre fonction depuis le code du programme.

Testez et vérifiez que tout fonctionne.