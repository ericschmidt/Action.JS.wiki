Here is a list of all of the classes/modules in Action.JS and all of their public constants/properties/methods.

This list is currently **more** up-to-date than the repo.

Quick Navigation:
* [Core](Class-&-Module-Reference#core)
* [Calc](Class-&-Module-Reference#calc)
* [Events](Class-&-Module-Reference#events)
* [I/O](Class-&-Module-Reference#io)
* [Util](Class-&-Module-Reference#util)
* [Display Objects](Class-&-Module-Reference#display-objects)    
    * [Text](Class-&-Module-Reference#text)
    * [Rectangle](Class-&-Module-Reference#rectangle)
    * [Image](Class-&-Module-Reference#image)
    * [Animation](Class-&-Module-Reference#animation)
    * [Sprite](Class-&-Module-Reference#sprite)

## Core

The core module handles some of the basic functionality of Action.JS, like managing the log and stage, running the frame loop, and drawing to the stage.

### Properties

* **action.pageLoadTime**

    *(read-only)* The time it took for the HTML page to be loaded.
* **action.stage**

    *(read-only)* The stage object, should it need to be used directly. I don't recommend using it directly.
* **action.stageX**

    *(read-only)* The x position of the upper-left corner of the stage in the window.
* **action.stageY**

    *(read-only)* The y position of the upper-left corner of the stage in the window.
* **action.stageWidth**

    *(read-only)* The width of the stage.
* **action.stageHeight**

    *(read-only)* The height of the stage.
* **action.numDisplayed**

    *(read-only)* The number of display objects currently on the stage.
* **action.fps**

    The frames per second of any animations. Setting this instantly changes the frames per second and starts the frame loop, dispatching the `action.events.ENTER_FRAME` event every frame.

### Methods

* **action.createLog(size, horiz)**

    *size (int)*: The width/height (depending on `horiz`) of the log on the page in pixels; default is 300  
    *horiz (Boolean)*: If `true`, the log will be horizontal across the bottom of the page; if `false`, it will be vertical along the right side of the page; default is `false`  
    Creates the log (a `div` element) for Action.JS; all output via `action.log()` will be written to this `div`
* **action.setLog(id)**

    *id (string)*: The ID of the DOM element on the page to use as the log  
    Sets a DOM element on the page to be the log; all output via `action.log()` will be written to this element.
* **action.createStage(x, y, width, height, bgColor, border)**

    *x (int)*: The x position of the upper-left corner of the stage in the window; default is 0  
    *y (int)*: The y position of the upper-left corner of the stage in the window; default is 0  
    *width (int)*: The width of the stage, in pixels; default is 800  
    *height (int)*: The height of the stage, in pixels; default is 600  
    *bgColor (string)*: The CSS-style color for the background of the stage; default is "#FFFFFF"  
    *border (string)*: The CSS style of the border (if any) for the stage; default is "1px solid #000000"  
    Creates the stage (a `canvas` element) for Action.JS. All graphics are drawn on this element.
* **action.setStage(id, bgColor)**

    *id (string)*: The ID of the `canvas` element to set as the stage  
    *bgColor (string)*: The CSS-style color for the background of the stage; default is "#FFFFFF"  
    Sets a `canvas` element on the page to be the stage; all graphics are drawn to this element.
* **action.kill()**

    Stops the current running frame loop (if any). This means the `action.events.ENTER_FRAME` event will no longer be dispatched until the frame loop starts again (which is done by setting `action.fps`).
* **action.log(info)**

    *info (string)*: Info to write to the log  
    Writes information to the Action.JS output log.
* **action.title(text)**

    *text (string)*: The title of the application/window  
    This can be used to quickly set the title of the window. It's handy to use for the title of your application.
* **action.clearStage()**

    Clears the stage. This is called automatically before every frame is rendered if the frame loop is running.
* **action.drawAll()**

    Draws all of the items on the display list to the stage. This is also called automatically every frame if the frame loop is running.
* **action.display(obj)**

    *obj (display object)*: The object to add to the display list  
    Adds an object (see [Display Objects](Class-&-Module-Reference#display-objects)) to the display list.
* **action.undisplay(obj)**

    *obj (display object)*: The object to remove from the display list  
    Removes an object (see [Display Objects](Class-&-Module-Reference#display-objects)) from the display list.
* **action.emptyDisplay()**

    Removes everything from the display list.

* **action.addEventListener(type, handler)**

    *type (string)*: The type of the event to listen for  
    *handler (function)*: The function to handle the event  
    Adds an event listener.
* **action.removeEventListener(type, handler)**

    *type (string)*: The type of the event being listened for  
    *handler (function)*: The function which handles the event  
    Removes an event listener.
* **action.dispatchEvent(type, data)**

    *type (string)*: The type of the event to dispatch  
    *data (object)*: Any data to pass with the event; this is accessible through the event's `detail` property  
    Dispatches an event with (optionally) some data about the event.

## Calc

The calc module contains useful constants and functions for calculating things; it handles both math and physics.

### Constants

* **action.calc.DEG2RAD** = Math.PI/180

    Multiply a degree value by this constant to convert to radians.
* **action.calc.RAD2DEG** = 180/Math.PI

    Multiply a radian value by this constant to convert to degrees.

### Methods

* **action.calc.inRange(val, lo, hi)**

    *val (number)*: The number to test  
    *lo (number)* The lower bound  
    *hi (number)* The upper bound  
    Checks if lo <= val <= hi.
* **action.calc.distance(p1x, p1y, p2x, p2y)**

    *p1x, p1y (numbers)*: The coordinates of the first point  
    *p2x, p2y (numbers)*: The coordinates of the second point  
    Calculates the distance between two points.
* **action.calc.rotate(px, py, cx, cy, theta)**

    *px, py (numbers)*: The coordinates of the point to rotate  
    *cx, cy (numbers)*: The coordinates of the point about which to rotate  
    *theta (number)*: The angle (in **radians**) through which to rotate the point  
    Rotates a specified point about another point by a certain angle. This returns an object with `x` and `y` properties.
* **action.calc.boundingBox(obj)**

    *obj (display object)*: The object for which to find the bounding box  
    Computes the axis-aligned bounding box of a display object. This returns an object with `x`, `y`, `width`, and `height` properties. Used in collisions.
* **action.calc.ptCollisionRect(px, py, obj)**

    *px, py (numbers)*: A point  
    *obj (display object)*: A display object  
    Returns true if the point specified by (`px`, `py`) lies within the bounding box of `obj`. Useful for collisions with the mouse.
* **action.calc.ptCollisionCirc(px, py, obj)**

    *px, py (numbers)*: A point  
    *obj (display object)*: A display object  
    Returns true if the point specified by (`px`, `py`) lies within the approximating circle of `obj`. Useful for collisions with the mouse and circular display objects where the bounding box is a bad approximation.
* **action.calc.collisionRect(obj1, obj2)**

    *obj1 (display object)*: A display object  
    *obj2 (display object)*: Another display object  
    Returns true if the bounding boxes of `obj1` and `obj2` are colliding.
* **action.calc.collisionCirc(obj1, obj2)**

    *obj1 (display object)*: A display object  
    *obj2 (display object)*: Another display object  
    Returns true if the approximating circles of `obj1` and `obj2` are colliding. Useful for circular display objects where the bounding box is a bad approximation.

## Events

The events module contains all of the event type constants as well as functions for adding event listeners.

### Constants

* **action.events.READY** = "ready"

    The ready event.
* **action.events.LOAD** = "load"

    The load event.
* **action.events.RESIZE** = "resize"

    The resize event, dispatched when the browser window is resized.
* **action.events.ENTER_FRAME** = "enterframe"

    The enterframe event, dispatched every frame when the frame loop is running.
* **action.events.CLICK** = "click"

    The mouse click event.
* **action.events.MOUSE_MOVE** = "mousemove"

    The mouse move event.
* **action.events.MOUSE_DOWN** = "mousedown"

    The mouse down event, dispatched when the mouse button is pressed.
* **action.events.MOUSE_UP** = "mouseup"

    The mouse up event, dispatched when the mouse button is released.
* **action.events.MOUSE_WHEEL** = "mouse_wheel"

    The mouse wheel event, dispatched when the mouse wheel is scrolled. This is implemented so as to be cross-browser compatible. The amount/direction of scroll can be found with the `detail.delta` property of the mouse event, and is positive when scrolling up and negative when scrolling down. Example:
    ```javascript
    action.addEventListener(action.events.MOUSE_WHEEL, function(event){
        action.log(event.detail.delta > 0 ? "Scrolled up!" : "Scrolled down!");
    });
    ```
* **action.events.KEY_DOWN** = "keydown"

    The key down event, dispatched when a key is pressed.
* **action.events.KEY_UP** = "keyup"

    The key up event, dispatched when a key is released.
* **action.events.TOUCH_START** = "touch_start"

    The touch start event, for use on mobile devices. Its usual properties ([see TouchEvent reference here](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent)) are accessible through the `detail` property of the event.
* **action.events.TOUCH_MOVE** = "touch_move"

    The touch move event, for use on mobile devices. Its usual properties ([see TouchEvent reference here](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent)) are accessible through the `detail` property of the event.
* **action.events.TOUCH_END** = "touch_end"

    The touch end event, for use on mobile devices. Its usual properties ([see TouchEvent reference here](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent)) are accessible through the `detail` property of the event.
* **action.events.DEVICE_MOTION** = "devicemotion"

    The device motion event, for use on mobile devices.
* **action.events.DEVICE_ORIENTATION** = "deviceorientation"

    The device orientation event, for use on mobile devices; dispatched when the device's orientation changes.

### Methods

* **action.events.bind(obj, type, handler)**

    *obj (display object)*: The display object to attach the event handler to  
    *type (string)*: The type of the event to listen for    
    *handler (function)*: The function to handle the event; this can optionally take the target object as a parameter  
    Attaches an event listener to a display object.
* **action.events.unbind(obj, type, handler)**

    *obj (display object)*: The display object the event handler is attached to  
    *type (string)*: The type of the event being listened for    
    *handler (function)*: The function handling the event    
    Removes an event listener from a display object.

## I/O

The I/O module contains information about the mouse and keyboard to make collecting input easier.

### Mouse Properties

* **action.mouse.x**

    *(read-only)* The x position of the mouse relative to the stage.
* **action.mouse.y**

    *(read-only)* The y position of the mouse relative to the stage.

### Keyboard Constants

These are the key codes for various keys on the keyboard, so you don't have to memorize them.

* **action.keyboard.ENTER** = 13
* **action.keyboard.SPACEBAR** = 32
* **action.keyboard.LEFT** = 37

    The left arrow key.
* **action.keyboard.UP** = 38

    The up arrow key.
* **action.keyboard.RIGHT** = 39

    The right arrow key.
* **action.keyboard.DOWN** = 40

    The down arrow key.
* **action.keyboard.A** = 65
* **action.keyboard.B** = 66
* **action.keyboard.C** = 67
* **action.keyboard.D** = 68
* **action.keyboard.E** = 69
* **action.keyboard.F** = 70
* **action.keyboard.G** = 71
* **action.keyboard.H** = 72
* **action.keyboard.I** = 73
* **action.keyboard.J** = 74
* **action.keyboard.K** = 75
* **action.keyboard.L** = 76
* **action.keyboard.M** = 77
* **action.keyboard.N** = 78
* **action.keyboard.O** = 79
* **action.keyboard.P** = 80
* **action.keyboard.Q** = 81
* **action.keyboard.R** = 82
* **action.keyboard.S** = 83
* **action.keyboard.T** = 84
* **action.keyboard.U** = 85
* **action.keyboard.V** = 86
* **action.keyboard.W** = 87
* **action.keyboard.X** = 88
* **action.keyboard.Y** = 89
* **action.keyboard.Z** = 90

## Util

The util module contains various utility functions.

### Properties

* **action.util.browser**

    This is an object describing the user's web browser, which contains the following properties:
    * **name**: The user's browser; one of "chrome", "firefox", "opera", "safari", or "msie"
    * **version**: The version of the user's browser
    * **os**: The user's operating system; one of "windows", "mac", "iOS", "linux", or "unknown"
    * **hasJava**: A Boolean which indicates if the user's browser has Java enabled
    * **agent**: The raw user agent string

### Methods

* **action.util.addEventHandler(elt, type, handler)**

    *elt (object)*: The object or DOM element to attach the handler to  
    *type (string)*: The event type to listen for  
    *handler (function)*: The function to handle the event  
    This is a cross-browser implementation of JavaScript's `addEventListener()`.
* **action.util.removeEventHandler(elt, type, handler)**

    *elt (object)*: The object or DOM element the handler is attached to  
    *type (string)*: The event type being listened for  
    *handler (function)*: The function that handles the event  
    This is a cross-browser implementation of JavaScript's `removeEventListener()`.
* **action.util.include(src, callback, last)**

    *src (string)*: The location of the file to load    
    *callback (function)*: The function to run once the file is loaded    
    *last (Boolean) (optional)*: Specifies whether to insert the new script last (true) or first (false) on the DOM; default is false   
    Loads an external script, calling the callback once it has been fully loaded.
* **action.util.extend(baseClass, childConstructor)**

    *baseClass (function)*: The base class to extend   
    *childConstructor (function)*: The function that will serve as the constructor of the child class    
    Extends a class. For example:
    ```javascript
    // this will extend the action.Sprite class to include a property called 'speed'
    var MyClass = action.util.extend(action.Sprite, function(speed){
        this.speed = speed;
    });
    // now we can make an instance of 'MyClass' with a speed of 5
    var myObject = new MyClass(5);
    ```
* **action.util.arrayRemove(arr, obj)**

    *arr (array)*: The array to remove an object from    
    *obj (object)*: The object to remove    
    Removes a specified object from an array.
* **action.util.elementPosition(elt)**

    *elt (DOM element)*: The DOM element to get the position of  
    Finds the position of a DOM element in the browser window.

# Display Objects

These are objects which can be added to the stage to be displayed.

## Text

This is a simple class for text areas you can place on the stage.

### Constructor

* **action.Text(font, text, fillStyle)**

    *font (string)*: The CSS-style font to use in the text area; the default is "16pt Arial"    
    *text (string)*: The text to display    
    *fillStyle (string)*: The CSS-style fill color of the text. Default is "#000000"    
    Creates a new `action.Text` instance. Example:
    ```javascript
    // this will create a text area which says "Hello, world!" in green 24pt Verdana
    var myText = new action.Text("24pt Verdana", "Hello, world!", "#007700");
    ```

### Properties

* **displayed**

    A Boolean you can use to check whether the text area is on the stage. It is not recommended to write to this variable.
* **x**

    The x position of the text area.
* **y**

    The y position of the text area.
* **width**

    The width of the text area. (Note: There is no height property because the height is equal to the font size)
* **center**

    A point describing the center (or anchor point) of the text area. This is the point on the text area which will be displayed at the (`x`, `y`) position on the stage.
* **rotation**

    The rotation of the text area, in degrees.
* **font**

    The CSS-style font to use in the text area; the default is "16pt Arial".
* **text**

    The text to display.
* **fill**

    The CSS-style fill color of the text. Default is "#000000".

### Methods

* **draw(stage)**

    *stage*: The stage to draw the text area to    
    This is called automatically every frame when a frame loop is running; if you are not using a frame loop, you can either call the main `action.drawAll()` function if you've added the text to the display list, or if you want to draw only this object, `myText.draw(action.stage)`. Usually you shouldn't need to call this directly.

## Rectangle

This is a simple class for creating rectangles.

### Constructor

* **action.Rectangle(width, height, fillStyle)**

    *width (number)*: The width of the rectangle    
    *height (number)*: The height of the rectangle    
    *fillStyle (string)*: The CSS-style fill color of the rectangle. Default is "#000000"    
    Creates a new `action.Rectangle` instance. Example:
    ```javascript
    // this will create a red 100x200 rectangle
    var myRect = new action.Rectangle(100, 200, "#770000");
    ```

### Properties

* **displayed**

    A Boolean you can use to check whether the rectangle is on the stage. It is not recommended to write to this variable.
* **x**

    The x position of the rectangle.
* **y**

    The y position of the rectangle.
* **width**

    The width of the rectangle.
* **height**

    The height of the rectangle.
* **center**

    A point describing the center (or anchor point) of the rectangle. This is the point on the rectangle which will be displayed at the (`x`, `y`) position on the stage.
* **scaleX**

    The scale of the rectangle in the x-direction, where 1 means its width on the screen is equal to its `width` property.
* **scaleY**

    The scale of the rectangle in the y-direction, where 1 means its height on the screen is equal to its `height` property.
* **rotation**

    The rotation of the rectangle, in degrees.
* **fill**

    The CSS-style fill color of the rectangle. Default is "#000000".

### Methods

* **draw(stage)**

    *stage*: The stage to draw the rectangle to    
    This is called automatically every frame when a frame loop is running; if you are not using a frame loop, you can either call the main `action.drawAll()` function if you've added the rectangle to the display list, or if you want to draw only this object, `myRect.draw(action.stage)`. Usually you shouldn't need to call this directly.

## Image

This is a class for displaying static images.

### Constructor

* **action.Image(src)**

    *src (string)*: The location of the image file    
    Creates a new `action.Image` instance. PNGs are recommended because they support transparency! Example:
    ```javascript
    // this will load the file 'images/myImage.png'
    var myImage = new action.Image("images/myImage.png");
    ```

### Properties

* **displayed**

    A Boolean you can use to check whether the image is on the stage. It is not recommended to write to this variable.
* **x**

    The x position of the image.
* **y**

    The y position of the image.
* **width**

    The width of the image.
* **height**

    The height of the image.
* **center**

    A point describing the center (or anchor point) of the image. This is the point on the image which will be displayed at the (`x`, `y`) position on the stage.
* **scaleX**

    The scale of the image in the x-direction, where 1 means its width on the screen is equal to its `width` property.
* **scaleY**

    The scale of the image in the y-direction, where 1 means its height on the screen is equal to its `height` property.
* **rotation**

    The rotation of the image, in degrees.
* **src**

    The location of the image file. This is initially set to the `src` parameter of the constructor. Resetting this variable immediately starts loading the specified image.

### Methods

* **load(handler)**

    *handler (function)*: The load event handler    
    Adds an event handler which is called when the image file has finished loading.

* **draw(stage)**

    *stage*: The stage to draw the image to    
    This is called automatically every frame when a frame loop is running; if you are not using a frame loop, you can either call the main `action.drawAll()` function if you've added the image to the display list, or if you want to draw only this object, `myImage.draw(action.stage)`. Usually you shouldn't need to call this directly.

## Animation

This is a class for displaying animations. They are loaded and stored as spritesheets, and the frames should be placed horizontally in order for the animation to play properly. Animations are automatically looped.

### Constructor

* **action.Animation(spritesheet, spriteWidth, spriteHeight)**

    *spritesheet (string)*: The location of the image file for the spritesheet    
    *spriteWidth (number)*: The width of one frame of the sprite (this should be constant)    
    *spriteHeight (number)*: The height of one frame of the sprite (this should be constant)    
    Creates a new `action.Animation` instance. PNGs are again recommended because they support transparency! Example:
    ```javascript
    // this will load the spritesheet 'assets/test_sprite.png', and we tell it one frame is 100x100
    var myAnim = new action.Animation("assets/test_sprite.png", 100, 100);
    ```

### Properties

* **displayed**

    A Boolean you can use to check whether the animation is on the stage. It is not recommended to write to this variable.
* **x**

    The x position of the animation.
* **y**

    The y position of the animation.
* **width**

    The width of the animation; this is set to the `spriteWidth` parameter of the constructor
* **height**

    The height of the animation; this is set to the `spriteHeight` parameter of the constructor
* **center**

    A point describing the center (or anchor point) of the animation. This is the point on the animation which will be displayed at the (`x`, `y`) position on the stage.
* **scaleX**

    The scale of the animation in the x-direction, where 1 means its width on the screen is equal to its `width` property.
* **scaleY**

    The scale of the animation in the y-direction, where 1 means its height on the screen is equal to its `height` property.
* **rotation**

    The rotation of the animation, in degrees.
* **numFrames**

    *(read-only)* The number of frames in the animation.
* **src**

    The location of the image file for the spritesheet; initially set to the `spritesheet` parameter of the constructor.
* **playing**

    *(read-only)* A Boolean indicating whether or not the animation is currently playing

### Methods

* **play(loop)**

    *loop (Boolean)*: Whether or not to loop the animation; default is false    
    Plays the animation.
* **stop()**

    Stops the animation.
* **load(handler)**

    *handler (function)*: The load event handler    
    Adds an event handler which is called when the image file for the spritesheet has finished loading.
* **draw(stage)**

    *stage*: The stage to draw the animation to    
    This is called automatically every frame when a frame loop is running; if you are not using a frame loop, you can either call the main `action.drawAll()` function if you've added the animation to the display list, or if you want to draw only this object, `myAnim.draw(action.stage)`. Usually you shouldn't need to call this directly.

## Sprite

A sprite is a display object that can have multiple states, each of which is a basic display object (Rectangle, Image, Animation). They can be used for characters in games for example, to store multiple animations for different actions.

### Constructor

* **action.Sprite()**

    Creates a new `action.Sprite` instance.

### Properties

* **displayed**

    A Boolean you can use to check whether the sprite is on the stage. It is not recommended to write to this variable.
* **x**

    The x position of the sprite.
* **y**

    The y position of the sprite.
* **width**

    The width of the sprite
* **height**

    The height of the sprite
* **center**

    A point describing the center (or anchor point) of the sprite. This is the point on the sprite which will be displayed at the (`x`, `y`) position on the stage.
* **scaleX**

    The scale of the sprite in the x-direction, where 1 means its width on the screen is equal to its `width` property.
* **scaleY**

    The scale of the sprite in the y-direction, where 1 means its height on the screen is equal to its `height` property.
* **rotation**

    The rotation of the sprite, in degrees.

### Methods

* **addState(name, obj)**

    *name (string)*: An identifying name for this state (for example, 'walk', 'jump', 'crouch', etc)    
    *obj (display object)*: The display object to use as this state    
    Adds a state to the sprite. **Note:** A display object can be in at most 1 sprite, as the sprite stores and uses a reference to the display object.
* **removeState(name)**

    *name (string)*: The identifying name of the state to be removed    
    Removes a state from the sprite.
* **showState(name)**

    *name (string)*: The identifying name of the state to show    
    Displays a certain state of the sprite.
* **draw(stage)**

    *stage*: The stage to draw the sprite to    
    This is called automatically every frame when a frame loop is running; if you are not using a frame loop, you can either call the main `action.drawAll()` function if you've added the sprite to the display list, or if you want to draw only this object, `mySprite.draw(action.stage)`. Usually you shouldn't need to call this directly.