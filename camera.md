# Camera

## Goal

The Camera object will provide a simple way to make the display follow a tracked GameObject.

## Camera object

This new `Camera` object will be able to follow another `GameObject` to compute its own position on the tracked `GameObject`.
The following speed for this object is computed with a simple factor, the `tween` factor. 

So the `Camera` object is a child of `GameObject `with 2 new attributes:

```java
class Camera extends GameObject {
- trackedObject:GameObject
- tweenFactor:float
+ render(App app, Render render):void
+ update(App app, Render render):void
}
```

## Computation of the update

The update process will compute the position of the camera according to the tracked object scaled by the tweenFactor.

```java
+update(app:App, dt:long):void
{
  x += (trackedObject.x - (view.width / 2) - this.x) * tweenFactor * dt;
  y += (trackedObject.y - (view.height / 2) - this.y) * tweenFactor * dt;
}
```