## Main design of the project

### Inspiration and idea:
1. My inspiration for this project came from seeing a paper called "WetBrush"[1] which detailed a painting system that uses fluid dynamics to achieve a realistic painting experience. 
2. I decided that I wanted to make a project that was cross platform and easy to share. For this reason I decided to make it browser based.

#### Tool choice:

##### Emscripten: 
Emscripten is a tool that can compile C/C++ code into javascript, specifically asm.js. Asm.js is a dialect of javascript that has the potential to out perform conventional javascript.
I chose emscripten because it allowed me to have a small amount of familiarity using C++ and would hopefully enable me to have greater performance than writing standard javascript.

##### Typescript:
I chose to use Typescript for most of my javascript side coding. Although this adds an extra build step, I think typescripts type system and other language features results in more robust code. 

##### Nodejs + Npm:
I use nodejs and npm for my build system and testing just because of its flexibility and ease of use with web applications.

##### Mocha and Chai:
Mocha is the testing framework I decided to use. I chose it because it seemed simple an flexible to get up and running. Chai is an assertion library that used for testing.

##### JQuery:
I used JQuery for most of the code that required listening to DOM events and any DOM manipulation.

##### Styling:
* Bootstrap V4 - styling and responsive layouts.
* Fontawesome - icons.
* Bootstrap-ColorPicker - Colorpicker.

### Key Design points:

#### Basic Premise
[[https://github.com/Gmadges/fluidPainter/blob/master/img/BasicLayout.png|alt=octocat]]

##### API design:
My main idea was to make the emscripten portion of the code act like an API. Another point of inspiration came from OpenCV and its use of the "Mat" class as a data structure that could be passed through different operations.

##### Buffers:
The system works around the idea of manipulating 'buffers' of data. I used 2D textures bound to a framebuffer to as my data structure. I wanted to use WebGL as a method of improving performance, therefore textures were my only choice to have accessible data.

##### Using Emscripten
Decided to let the main loop be controlled by the javascript portion for maximum flexibility to the user. I used emscriptens in built cpp binding code "Embind" as my tool of choice to create javascript bindings.

##### Fluid solving:
GPU Gems was a main source of info for the fluid simulation. I had to manipulate the code slightly to work for webGL.
look at the other webgl chrome experiemnt for a look at what webGL 1.0 is capable of producing.

##### User input:
User interaction proved to be quite tricky. Interaction between the typescript layer and emscripten proved to be not the easiest thing to do.
I kept most user input code on the javascript side to give the greatest flexibilty.
generate vertex arrays and such on the fly with textures strethed across them.
and I use an array style stucture in asm to store for easier code manipulation on the thingy side

##### Undo/Redo
wrote a generic class to handle this. suited itself to TDD so i did that.
problem was that i wanted to instantiate a set amount of buffers and not have to recreate them due to performance and a limited amount of buffers being available.

#### Trade Offs:
* Using the embind functionality also resulted in linker errors when using .h and .cpp files. Therefore i chose the decision to use .hpp files.
* Using Emscripten to handle webgl makes it very difficult to use pass data at run time. One example of how limiting this can be is that I wanted to implement the ability to load an image that the user can manipulate. you can not pass file data directly to emscripten, therefore I thought I could work around this by loading the image to a texture in javascript and then passing the texture id to be bound by the emscripten code. I could not get this to work because texture id's are not used with webGL and the ids being generated in emscripten were being done by itself not webGL. Maybe this is possible with a lot of hacking but i doubt it is worth it.   

#### Improvements:
* Improved user input. There are still artifices when the brush moves quickly across the canvas.
* Better visualisation of the fluid. I think the best improvement would be to add a level of depth to the image. One idea I had was to use pressure buffer as a bump/normal map because it would give and idea of the density of the fluid.
* Support Mac OSX. I was unable to solve the problems found on Mac machines. I think it is something related to the webGL drivers.
* Boundary checks on the fluid solver should be implemented.
* Additional user control and expansion. e.g. the ability load own brush textures and canvas images. It would also be cool from a developers standpoint to support custom shaders being used with buffers.

#### References:
1. Chen, Z., Kim, B., Ito, D. and Wang, H., 2015. Wetbrush: Gpu-based 3d painting simulation at the bristle level. ACM Transactions on Graphics (TOG), 34(6), p.200.
2. Harris, M.J., 2005, July. Fast fluid dynamics simulation on the GPU. In SIGGRAPH Courses (p. 220).