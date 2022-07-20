This section will presents everything to know about the shapes. The differents kind of shapes are:
* **CadeShapeLeaf2D**: Basic shapes with a simple form
* **CadeShapeLabel**: Basic text
* **CadeShapeImage**: Basic image display
* **CadeShapeContainer**: Addition of multiple shapes
* **Advanced features**: The differents features you can do on the shapes

# CadeShapeLeaf2D

The most simple shape. Use this to display a simple geometric form.

```st
view := CadeView new open.

"A rectangle"
shape1 := CadeShapeLeaf2D shape: (0@0 extent: 50@100).
shape1 fillColor: (Color blue).
shape1 coordinates: 20@20.

"A circle"
shape2 := CadeShapeLeaf2D shape: (CadeCircle center: 0@0 radius: 30).
shape2 fillColor: (Color red).
shape2 coordinates: 300@100.

"A rectangle with soft angle"
shape3 := CadeShapeLeaf2D shape: (CadeRoundedRectangle origin: 0@0 size: 100@50 round: 20).
shape3 fillColor: (Color green darker).
shape3 coordinates: 50@150.

"A curve"
shape4 := CadeShapeLeaf2D shape: (CadeBezier start: 0@0 end: 0@50 controlPoint1: 25@25 controlPoint2: 50@50).
shape4 fillColor: (Color yellow).
shape4 coordinates: 300@200.

"A custom shape (a triangle)"
shape5 := CadeShapeLeaf2D shape: (CadePolyline vertices: {0@0. 0@100. 50@50}).
shape5 fillColor: (Color pink).
shape5 coordinates: 100@250.

view addShape: shape1.
view addShape: shape2.
view addShape: shape3.
view addShape: shape4.
view addShape: shape5.
```

In the screenshot bellow, we can observe the basic form we can display with Cade. We can display much complexe form using `CadePolyline`.

![cade_shapes](https://user-images.githubusercontent.com/34318678/179541159-a2df08e8-2b16-443f-94dc-903686e3270e.png)

# CadeShapeLabel

# CadeShapeImage

# CadeShapeContainer

# Advanced features

## Modifying the color and the stroke

### Change the fill color of a shape

To change the color that fill the shape you have to use the method `fillColor:`. We will see different way to use this method:

* with `Color`
* with `AthensCairoGradientPaint`

#### With Color

We can directly use the default color object of Pharo.

```st
view := CadeView new open.

"Create shapes and add them to the view."
shape1 := CadeShapeLeaf2D shape: (0@0 extent: 200@200).
view addShape: shape1.
shape2 := CadeShapeLeaf2D shape: (50@50 extent: 200@200).
view addShape: shape2.
shape3 := CadeShapeLeaf2D shape: (100@100 extent: 200@200).
view addShape: shape3.
shape4 := CadeShapeLeaf2D shape: (150@150 extent: 200@200).
view addShape: shape4.

"Simple blue color"
shape1 fillColor: (Color blue).

"From a hexadecimal value"
shape2 fillColor: (Color fromHexString: 'B00778').

"From RGB value"
shape3 fillColor: (Color r: 0.1 g: 0.2 b: 0.3).

"With transparency added"
shape4 fillColor: (Color green alpha: 0.3).
```

![image](https://user-images.githubusercontent.com/34318678/179923230-300cd835-6bac-44af-8683-237d640530f1.png)


#### With AthensCairoGradientPaint

We use `AthensCairoGradientPaint` to create a soft transition between multiple Color in Pharo. There is two type of gradiant we can make: linear or radial.

Example with linear gradient:

```st
view := CadeView new open.

shape := CadeShapeLeaf2D shape: (0@0 extent: 400@400).
view addShape: shape.

color := AthensCairoGradientPaint
    createLinearGradient: { 
	(0 -> Color red).
	(0.2 -> Color pink).
	(0.4 -> Color white).
	(0.6 -> Color cyan).
	(0.8 -> Color blue).
	(1 -> Color yellow)}
    start: 0@0
    stop: 0@400.

shape fillColor: color.
```
![image](https://user-images.githubusercontent.com/34318678/179930752-178291f8-3476-4174-bd5b-53206f05a7e1.png)
![image](https://user-images.githubusercontent.com/34318678/179931170-2657a944-e4a8-4b72-b6f4-e52eb8fdf8f2.png)


Example with radial gradient:
```st
view := CadeView new open.

shape := CadeShapeLeaf2D shape: (0@0 extent: 400@400).
view addShape: shape.

color := AthensCairoGradientPaint
    radialBetween: 200 @ 150
    extending: 250
    and: 0 @ 0
    extending: 0
    withColorRamp: { 
        (0 -> Color black).
        (0.1 -> Color blue).
        (0.5 -> Color red).
        (1 -> Color yellow) }.

shape fillColor: color.
```
![image](https://user-images.githubusercontent.com/34318678/179925711-ab670867-b24e-4683-9c8e-6f10fe0fe724.png)
![image](https://user-images.githubusercontent.com/34318678/179929322-f0012f2a-1223-4512-8ac8-a75c15fd66fd.png)

### Change the stroke style

There are 2 methods to change the stroke arround a shape:
* `strokeColor:` to just add a simple stroke arround the shape with a default size of 1 pixel.
* `strokeColor:width:` to add a stroke and to precise it's size.

You can add any color you want from `Color` or `AthensCairoGradientPaint`. Important to note, the interraction of a stroked shape is arround the shape and not arround the shape and the stroke.

```st
view := CadeView new open.

default := CadeShapeLeaf2D shape: (CadeCircle center: 100@200 radius: 25).
default fillColor: (Color blue).
view addShape: default.

shape1 := CadeShapeLeaf2D shape: (CadeCircle center: 200@100 radius: 50).
shape1 fillColor: (Color red).
view addShape: shape1.

shape2 := CadeShapeLeaf2D shape: (CadeCircle center: 200@300 radius: 50).
shape2 fillColor: (Color red).
view addShape: shape2.

"We stroke the shapes"
default strokeColor: Color black.
shape1 strokeColor: Color black width: 40. 
shape2 strokeColor: Color black translucent width: 40.

"A bit of interraction on shape2"
shape2 onEvent: #mouseEnter executeAction: [ shape2 fillColor: Color yellow ].
shape2 onEvent: #mouseExit executeAction: [ shape2 fillColor: Color red ].
```

![Pharo_VvQdgUwIRU](https://user-images.githubusercontent.com/34318678/179940066-0fcf1451-1a00-4383-8024-0ed52b5a87b6.gif)

## Modifying the position of a shape

It' possible to change the position of a shape in the model with different methods:

* `x:` to change the horizontal position of a shape.
* `y:` to change the vertical position of a shape.
* `coordinates:` to change the horizontal and the vertical position of a shape.

For example, lets start by creating a simple hierachy of shapes. In a playground execute the following code:

```st
view := CadeView new open.

"A container"
container1 := CadeShapeContainer new.
view addShape: container1.

bg1 := CadeShapeLeaf2D shape: (0@0 extent: 200@200).
bg1 fillColor: (Color blue).
container1 addShape: bg1.

"A container inside the first container"
container2 := CadeShapeContainer new.
container1 addShape: container2.

bg2 := CadeShapeLeaf2D shape: (0@0 extent: 100@100).
bg2 fillColor: (Color red).
container2 addShape: bg2.

shape := CadeShapeLeaf2D shape: (0@0 extent: 20@20).
shape fillColor: (Color yellow).
container2 addShape: shape.
```

![image](https://user-images.githubusercontent.com/34318678/179550599-1a60d3d3-bc1a-456d-a2bd-92304be2f070.png)

![image](https://user-images.githubusercontent.com/34318678/179546027-4dd6d106-ef10-424a-bf42-03781a7b2f93.png)

The container1 with a blue background contains a container2 with the red background. The container2 contains a shape in yellow. All poistion start at `0@0`.

We will use the methods coordinates to move the `container1` in the center of the view. In the same playground execute the following code:

```st
container1 coordinates: 100@100.
```

![image](https://user-images.githubusercontent.com/34318678/179546909-097c9018-a799-4cff-935c-fead0dff9f97.png)

All the shapes inside the `container1` moved. Then we will move the yellow `shape` a bit to the right.

```
shape x: 60.
```

![image](https://user-images.githubusercontent.com/34318678/179547594-e28371ee-a745-4254-891e-df8f1e913cdd.png)

The shape moved 60 pixel to the right. In fact if we inspect the result of the method `shape coordinates.` we can see that the coordinate of the shape is now `60.0@0`. Note that it didn't added the first translation of the `container1` of 100 pixel. The coordinates are always relatives to the direct parent of a shape. To prove it, we will move the container 2 on the horizontal axis.

```st
container2 y: -50.
```

![image](https://user-images.githubusercontent.com/34318678/179548835-a5978e95-e11e-43d8-b69f-58040ea3cb4b.png)

If we inspect the different coordinates of every shapes we now have:

* `container1` → `100.0@100.0`
* `bg1` → `0 @ 0`
* `container2` → `0@ -50.0`
* `bg2` → `0 @ 0`
* `shape` → `60.0 @ 0`


## Add a rotation to a shape

## Add a transformation to a shape