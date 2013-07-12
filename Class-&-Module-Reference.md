Here is a list of all of the classes/modules in Action.JS and all of their public constants/properties/methods.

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

    Clears the stage. This is called automatically before every frame is rendered if a frame loop is running.
* **action.drawAll()**

    Draws all of the items on the display list to the stage.
* **action.display(obj)**

    *obj (display object)*: The object to add to the display list  
    Adds an object (see Display Objects) to the display list.
* **action.undisplay(obj)**

    *obj (display object)*: The object to remove from the display list  
    Removes an object (see Display Objects) from the display list.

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