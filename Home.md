```lua
camera = playmat.newCamera( w,h, x,y, r, zoom, fov, offset )
```
Returns a camera object, which is used to store settings for this library's main drawing functions.

Type | Argument | Description  
------------- |:-------------:|:-----:
number  | width | The width of the view window (in pixels) that it will render at.
number  | height | The height of the view window (in pixels) that it will render at.
number  | x | The x position of the camera, in texture coordinates.
number  | y | The y position of the camera, in texture coordinates.
number  | r | The rotation of the camera (in radians)
number  | zoom | The camera zoom.
number  | fov | The camera's relative y-scale, it stretches based on the percentage. (e.g. 2.0 is twice as far, 0.5 is half.)
number  | offset | The camera's center offset, it changes where the center is rendered. (0.5 is the middle of the view port, 2.0 is twice below.)

```lua
camera = playmat.drawPlane( image, camera, ox,oy, x,y,w,h)
```
Draws a Mode7 style plane with the camera object.

Type | Argument | Description  
------------- |:-------------:|:-----:

```lua
camera = playmat.putSprite( camera, image, x,y, r, sx,sy, ...)
```
Buffers a sprite to draw.
