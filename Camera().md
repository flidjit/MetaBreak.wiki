## # Camera.location 
    is a list of two integers representing the map segment that the player can see. Each integer represents an axis on the screen in pixels. [0] is the x axis, and [1] is the y axis.

## # Camera.target 
    is a second location that the camera needs to move towards.

### Camera.update() 
    moves the Camera.location towards the Camera.target one step each frame.