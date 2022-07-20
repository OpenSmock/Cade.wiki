In this section we will see how to create a new view in Cade and add shapes to it.

# Opening a CadeView

First open a Playground in your Pharo instance and run the code bellow:

```st
view := CadeView new open.
```

A window labeled `Cade View` should open in the current world. This window will diplay the graphics of your application and also will be used to interract with the event associated with your view.

There are differents options to open a CadeView in the current World. For instance, it's possible to specified a size for the window, the default size is `400@400`.

```st
view := CadeView new openSize: 800@800.
```

It's also possible to specified a specific label for the window.

```st
view := CadeView new open: 'My first CadeView :)' size: 800@800.
```

Currently, our window doesn't display anything. Because the `model` of the view is empty. You can inspect the model with an inspector, there are multiple ways to do it. I will show you one of them. Select the `view` in the playground, right clic on it and use `Inspect It`.

https://user-images.githubusercontent.com/34318678/179202265-52f651be-6356-488f-8114-b172339b3ed7.mp4


In the inspector select the `model`. A custom inspector tab call `Cade - Tree` should be visible. It's currently empty because we do not have any shape in our model.

https://user-images.githubusercontent.com/34318678/179202214-cba2b7a1-36d9-45d3-931d-18f94ce8109b.mp4

# Adding a shape to your view

There is multiple way to add a shape to the `CadeView`. We can use the method `addShape:`.

```st
view := CadeView new open.

"Adding a basic shape to the view"
shape := CadeShapeLeaf2D shape: (0@0 extent: 50@100).
shape fillColor: (Color blue).

view addShape: shape.
```

https://user-images.githubusercontent.com/34318678/179204157-dea61791-ad99-4b5e-8a10-70353519f472.mp4

For more information about the shapes, refere to this section -- *Ajouter ici la section shape* --



