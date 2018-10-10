# Basic Game Framework

This is some pages explaining why this project exists, and what are the goals of such *framework".
In the scope of some tutorials and a book writing about Game Development on Java, I need to experiment some concepts and some patterns, that seems to be some common ones in the indie industrie.

## Components

### App

This is the Main class with loop and CLI integration.

This main class implements `Runnable` and `KeyListener` interface to provide a thread instance for execution, and a Key input interface to process `KeyEvent` messages. This remains in the standard JDK with java 1.8 compatibility level.

This implements a `GameLoop` pattern with a maintained frame rate mechanism, providing `initialization`, `update` and `render`'ing features.

the App interface is :

```Java
class App{
  // internals
  -title:String
  -thread:Thread

  // Constructor
  +App(title:String)

  // Graphics
  -buffer:BufferedImage
  -viewport:Rectangle
  -draw2Screen()
  -clearRenderingBuffer()
  -parseArgs(args:String[])

  // Loop mechanism
  +run()
  +initialize()
  +update(long dt)
  +render(graphics2D g)

  // Key event processing
  +keyPressed(KeyEvent e)
  +keyReleased(KeyEvent e)
  +keyTyped(KeyEvent e)

  //entry Point
  +main(args:String[])
}
```
*Pseudo code of App signature*

### GameObject

The Object class managed by Main class App. support both simple rectangle and images.

See below the UML implementation like :

```Java
class GameObject {

  // identification
  +id:long
  +name:string

  // geometry
  +x:int
  +y:int
  +width:int
  +height:int
  +boundingBox:Rectangle // will be a specific object later.

  // physic attributes
  +dx:float
  +dy:float
  +friction:float
  +elasticity:float

  //loop actions implementation
  +update(dt:long)
  +render(g:Graphics2D)

  // Builder pattern
  +builder(name:String)

  // add accessors here ...
}
```
*Pseudo code of GameObject signature*

## Next Services

### Collision

*TODO Will provide a Collision detection system and response mechanism*

### Sounds

*TODO will insure music and sound sample play with loop and volume mechanism*

### GameStateManager

*TODO provide the State mùanagement to switch seamlessly from one state to another.*

#### GameState

*TODO must provide a multi state implementation management to deploy multiple game play and behavior in the same game*

