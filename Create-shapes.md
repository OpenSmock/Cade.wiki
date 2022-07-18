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