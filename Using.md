### Serving the webpage locally

#### Using Browser-sync
```bash
$ gulp "browser-sync"
```
or 
```bash
$ npm run build
```
Will also build the project and serve up the page.

#### Using Python
If you don't want to use npm, the easiest method is to serve up the build directory locally using python.
```bash
$ python -m SimpleHTTPServer
```
this by default runs on localhost:8000
```bash
$ python -m SimpleHTTPServer 8080
```
You can pass a port number if that is already taken.

#### Going to a website (The easy choice)

I have a copy running [here.](http://swadgescode.xyz/test/index.html).

### Controls
* __Save Button__ - Clicking this opens a new tab with a .png of the current canvas. This can be used for downloading.
* __Reset button__ - Resets the canvas to blank.

##### Brush:
* __Size__ - Adjust this to set the approximate size of the brush in pixels.
* __Color__ - Select color of paint being applied.
* __Alpha__ - Adjust this to set the paints alpha(transparency). It ranges from 0 - 1.
* __Brush__ - Select a shape to use as the brush.
* __Dry Brush__ - This switches off any new paint being applied and allows you to push the paint around with the brush.

##### Canvas:
* __Scale__ - This refers to the scale of the canvas. For example working on a canvas of size 100x100px with scale 0.5, means that we would only be simulating 5,000 values instead of 10,000, giving a major performance improvement. Changing this will reset the canvas.
* __Size__ - Adjust this to change the size of the paint canvas. This will reset the canvas.
* __Undo__ - Undoes the last brush stroke. can undo a maximum of 4 brush strokes. Key shortcuts: U and Ctrl+Z.
* __Redo__ - Redoes the undone brush stroke. Key shortcuts: R and Ctrl+Y.

##### Fluids:
* __Pressure Iterations__ - This is the amount of iterations the pressure solver carries out. A higher number results in a more accurate simulation.
* __Frames Per Second__ - This value sets the desired frames per second for the canvas to render at.
* __Brush Force__ - Adjusts the amount of force exerted by the brush.
* __Liquid Timeout__ - The is the time in seconds that the canvas will continue to simulate after the mouse button has been lifted. A timeout of 0 will result in the fluid simulating indefinitely. 
* __Dissipation__ - The dissipation value affects the advection of the simulation. The lower the value the quicker the fluid will slow. A value of 1 will mean that the fluid will not slow.