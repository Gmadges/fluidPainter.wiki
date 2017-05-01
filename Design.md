## Main design of the project

### Inspiration and idea:
1. My inspiration for this project came from seeing a paper called "WetBrush" which detailed a painting system that uses fluid dynamics to acheive a reaistic painting experience. 
2. I decided that i wanted to make a project that was cross platform and easy to share. For this reason I decided to make it browser based.

#### Tool choice:

##### Emscripten: 
Emscripten is a tool that can compile C/C++ code into javascript, specifically asm.js. Asm.js is a dialect of javascript that can be more performant.
I chose emscripten because it allowed me to have a small amount of familiarity using C++ and would hopefully enable me to have greater performance than writing standard javascript.

##### Typescript:
I chose to use Typescript for most of my javascript side coding. Although this adds an extra build step, I think typescripts type system and other language features results in more robust code. 

##### Nodejs + Npm:
I use nodejs and npm for my build system just because of its flexibility and ease of use with web applications.

##### Mocha:
Mocha is the testing framework I decided to use.

##### JQuery:
I used JQuery as a helper library for working with the html DOM.

##### Styling:
* Bootstrap V4 - styling and responsive layouts.
* Fontawesome - icons.
* Bootstrap-ColorPicker - Colorpicker.

### Key Design points:

#### Basic Premise
[[https://github.com/Gmadges/fluidPainter/blob/master/img/BasicLayout.png|alt=octocat]]

##### API design:
My main idea was to make the emscripten portion of the code act like an API. Another point of inspiration came from OpenCV and its use of the "Mat" class as a data structure that could be passed thorugh different operations.

##### Buffers:
The system works around the idea of manipulating 'buffers' of data. I used 2d textures bound to framebuffers to as my buffer data structure. I wanted to use WebGL as a method of improving performance, therefore textures were my only choice to have accessible data.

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
Code readability using .hpp files instead of standard .h/.cpp due to linking errors and embind.
I put input above performance. I could have throttled the input somewhat.
But i wanted the user experience to be solid.

#### Improvements:
* Improved user input. There is still artifects then the brush is moves quickly.
* Better visualisation of the fluid to provide depth. You could use the pressure buffer to show depth. //todo
* Get it working on mac
* boundary checks on the fluid solver should be implemented
* More user control and expansion. e.g. load own brushes and starter image and create own shaders.

#### References:
Chen, Z., Kim, B., Ito, D. and Wang, H., 2015. Wetbrush: Gpu-based 3d painting simulation at the bristle level. ACM Transactions on Graphics (TOG), 34(6), p.200.
Harris, M.J., 2005, July. Fast fluid dynamics simulation on the GPU. In SIGGRAPH Courses (p. 220).