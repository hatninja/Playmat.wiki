```lua
camera = PM.newCamera( w,h, x,y, r, zoom, fov, offset )
```
Returns a [Camera](Camera) object, which is used to store data for the library's main drawing functions.

Type | Argument | Description  
------------- |:-------------:|:-----:
number  | width | The width of the view window (in pixels) that it will render at.
number  | height | The height of the view window (in pixels) that it will render at.
number  | x | The x position of the camera, in texture coordinates.
number  | y | The y position of the camera, in texture coordinates.
number  | r | The rotation of the camera (in radians)
number  | zoom | How many world pixels wide your window will render.
number  | fov | The camera's relative y-scale, it stretches based on the percentage. (e.g. 2.0 is twice as far, 0.5 is half.)
number  | offset | The camera's center offset, it changes where the center is rendered. (0.5 is the middle of the view port, 2.0 is twice below.)
---
```lua
camera = PM.drawPlane( camera, image, ox,oy, x,y,w,h)
```
Draws a Mode7 style plane with the camera object.

Type | Argument | Description  
------------- |:-------------:|:-----:
Camera   | camera | The camera to use.
Drawable | image | The image to use.
number   | ox | X offset of the plane (in world pixels)
number   | oy | Y offset of the plane (in world pixels)
boolean  | wrap | If on, the plane will wrap and draw indefinitely. It is off by default.
number   | x | The x offset of the drawing window.
number   | y | The y offset of the drawing window.
number   | w | The width of the drawing window.
number   | h | The width of the drawing window.
---
```lua
camera = PM.putSprite( camera, image, quad, x,y, r, sx,sy, ...)
```
Buffers a sprite to draw.

Type | Argument | Description  
------------- |:-------------:|:-----:
Camera   | camera | The camera to buffer.
Drawable | image | The image to use.
Quad     | quad | A quad to use with the image.
number   | x | X position of the sprite in the world.
number   | y | Y position of the sprite in the world.
number   | r | The rotation of the sprite.
number   | sx | The x-scale (or width) the sprite (In world pixels)
number   | sy | The y-scale (or height) the sprite (In world pixels)
... | ... | The rest is the same as [love.graphics.draw](https://love2d.org/wiki/love.graphics.draw)
---
```lua
camera = PM.renderSprites(camera)
```
Draws all the sprites in the cameras buffer with a proper drawing order. It will also clear the buffer after it is done.

Type | Argument | Description  
------------- |:-------------:|:-----:
Camera | camera | The camera's buffer to render.
---
```lua
PM.toScreen(cam,x,y)
```
Translates world coordinates to screen coordinates.

Type | Argument | Description
------------- |:-------------:|:-----:
Camera | camera | The camera settings to use.
number | x | The world x coordinate.
number | y | The world y coordinate.
---
```lua
PM.toWorld(cam,x,y)
```
Translates screen coordinates to world coordinates. Good for mouse gameplay.

Type | Argument | Description  
------------- |:-------------:|:-----:
Camera | camera | The camera settings to use.
number | x | The screen x coordinate.
number | y | The screen y coordinate.

