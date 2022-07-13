In this section we will see how to create a new view in Cade and add shapes to it.

# Opening a CadeView

First open a Playground in your Pharo instance and run the code bellow:

```st
view := CadeView new open.
```

A window labeled `Cade View` should open in the current world. This window will diplay the graphics of your application and also will be used to interract with the event associated with your view.

There are differents options to open a CadeView in the current World. For instance, it's possible to specified a size for the window with:

```st
view := CadeView new openSize: 800@800.
```

The default size is `400@400`.

It's also possible to specified a specific label for the window with:

```st
view := CadeView new open: 'My first CadeView :)' size: 800@800.
```

# Adding a shape to your view

Currently, our window doesn't display anything. Because the `model` of the view is empty. You can inspect the model with an inspector, there are multiple ways to do it. I will show you one of them. Select the `view` in the playground, right clic on it and use `Inspect It`.

-- Ici GIF de l'opération --

In the inspector select the `model`. A custom inspector tab call `Cade - Tree` should be visible. It's currently empty because we do not have any shape in our model.

-- Ici GIF de l'opération --
