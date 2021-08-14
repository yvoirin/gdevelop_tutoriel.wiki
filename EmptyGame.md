# Apprendre les bases avec un jeu

## Créer un simple jeu 

Pour débuter un jeu sans aucun élément, il faut choisir CREATE A NEW PROJECT

[[/images/gdevelop-empty-game-create-new.png|width=200px|frame]]

Choisir Empty game. On disposera d'un jeu vierge.

[[/images/gdevelop-empty-game-create-empty-game.png|width=200px|frame]]

## Créer une scène

Le jeu ne dispose pas de scènes. Une scène est un espace dans lequel on peut mettre des éléments et définir des interactions.

[[/images/gdevelop-empty-game-empty-scene.png|width=200px|frame]]

On ajoute une scène.

[[/images/gdevelop-empty-game-create-scene.png|width=200px|frame]]

On peut renommer la scène. L'idéal est de nommer les scènes afin d'organiser son jeu.

[[/images/gdevelop-empty-game-rename-scene.png|width=200px|frame]]

Maintenant si on souhaite travailler dans la scène, on clique sur le nom de la scène (ex: Main)

[[/images/gdevelop-empty-game-open-scene.png|width=200px|frame]]

La scène vide s'ouvre avec 2 onglets (1 - la scène graphiquement, 2 - les événements)

[[/images/gdevelop-empty-game-panels-scene.png|width=200px|frame]]

On y voit aussi les sections :

* 3 - Les propriétés de la scène (comme la couleur, la taille, ...)
* 4 - Le contenu de la scène (essentiellement les éléments graphiques)
* 5 - Les objets graphiques (ce sont des éléments que l'on peut utiliser dans la scène)
* 6 - Les instances (lorsqu'un objet est utilisé dans la scène, il devient une instance avec une certaine position et certaines propriétés)
* 7 - Les couches (afin de garantir une parfait représentation des éléments, on utilise des couches)

Le deuxième onglet concerne les événements de la scène. En fait on y définira les interactions entre les éléments et l'utilisateur.

[[/images/gdevelop-empty-game-events-scene.png|width=200px|frame]]

## Ajouter un objet

On peut ajouter un objet (comme un personnage) en cliquant sur Add a new object

[[/images/gdevelop-empty-add-new-object.png|width=200px|frame]]

On dispose d'objet dans une librairie (1) ou on peut créer depuis zéro notre propre objet (ex: un personnage)

[[/images/gdevelop-empty-object-from-store-or-scratch.png|width=200px|frame]]

On va choisir un personnage prédéfini.

[[/images/gdevelop-empty-add-new-object-elf-from-store.png|width=200px|frame]]

On va confirmer que l'on ajoute le personnage.

[[/images/gdevelop-empty-add-new-object-elf-from-store-step2.png|width=200px|frame]]

Le personnage est dans la liste des objets de la scène, mais il n'est pas présent comme Instance car on ne l'a pas encore utilisé dans la scène.

[[/images/gdevelop-empty-new-object-in-the-scene.png|width=200px|frame]]

On peut glisser le personnage dans la scène pour l'utiliser.

[[/images/gdevelop-empty-drag-drop-object-in-the-scene.png|width=200px|frame]]

Il devient une instance du jeu.

[[/images/gdevelop-empty-add-new-object-elf-instance-in-the-scene.png|width=200px|frame]]

## Ajouter une interaction

Une interaction est une sorte d'événement lié à la scène. Un événement est composé d'une condition et d'un bloc de réalisation (instructions à réaliser si la condition est vérifiée).

On va ajouter un simple événement.

[[/images/gdevelop-empty-add-new-event.png|width=200px|frame]]

On dispose maintenant d'un événement vide (conditions et actions vides)

[[/images/gdevelop-empty-add-event-explanation.png|width=200px|frame]]

Je souhaite effacer l'objet quand je clique sur l'objet avec la souris.

Avec GDevelop je vais devoir créer un événement avec les conditions suivantes :

* je vérifie si la souris se trouve au-dessus de l'objet
* je vérifie que le bouton gauche est pressé

Si les conditions sont vérifiées, je détruis l'objet (DELETE).

Quand on ajoute une condition, GDevelop liste les objets présents dans la scène. Pour chaque objet vous avez les conditions que vous pouvez utiliser.

[[/images/gdevelop-empty-event-conditions-related-to-object.png|width=200px|frame]]

On choisit de détecter quand la souris est au-dessus de l'objet.

[[/images/gdevelop-empty-add-event-mouse-on-object.png|width=200px|frame]]

On doit aussi ajouter une deuxième condition qui est de détecter si le bouton gauche est cliqué. On doit utiliser l'onglet Other conditions.

[[/images/gdevelop-empty-add-event-mouse-clicked.png|width=200px|frame]]

On doit maintenant déclarer une action à réaliser. On choisit de détruire l'objet.

[[/images/gdevelop-empty-add-event-action-delete.png|width=200px|frame]]

## Visualiser le résultat

On peut tester le résultat en exécutant le projet.

[[/images/gdevelop-empty-execute-game.png|width=200px|frame]]

On peut tester le résultat en exécutant le projet.

[[/images/gdevelop-empty-test-game-step-1.png|width=200px|frame]]

L'objet disparaît quand on clique dessus.

[[/images/gdevelop-empty-test-game-step-2.png|width=200px|frame]]