# Design
This page is going try and discuss some of the design decisions I've made.

## Main design of the project

### Inspiration and idea:
ref the fluid paper
browser based for cross platform
and tackle issues in a new medium

### Basic Premise

[[https://github.com/Gmadges/fluidPainter/blob/master/img/BasicLayout.png|alt=octocat]]
[[https://github.com/Gmadges/fluidPainter/blob/master/img/BasicLayout.svg|alt=octocat]]

This is would be a braser based web app.
I decided to make most of the display code seperate to the emscripten layer for ease and speed when prototyping thr 

#### Tool choice:
##### Emscripten: 
Emscripten is a tool that can compile C/C++ code into javascript, specifically asm.js. Asm.js is a dialect of javascript that can be more performant.
I chose emscripten because it allowed me to have a small amount of famialarity using C++ and would hopefully enable me to have greater performance than standard javascript.

##### Typescript:
I chose to use typescript for most of my javascript side coding. Although this adds an extra build step, I think typescripts type system and other features allows for more robust code creation. 

##### Nodejs + Npm:
I use nodejs and npm for my build system just because of its flexibility.

##### Mocha:
Mocha is the testing framework i decided to use.

##### Styling:
* Bootstrap V4
* Fontawesome
* Bootstrap - Colorpicker

#### Key Design points:
##### API design:
Tried to make the emscripten side of things an api style.

##### Buffers:
The system works around the idea of manipulating 'buffers' of data. I used 2d textures bound to framebuffers to as my buffer data structure. I wanted to use WebGL as a method of improving performance, therefore textures were my only choice.

##### fluid solving
ref gpu gems fast fluid solving as my main point of contact
look at the other webgl chrome experiemnt for a look at what webGL 1.0 is capable of.

##### user input
User interaction proved to be quite tricky. Interaction between the typescript layer and emscripten proved to be not the easiest thing to do.
I kept most user input code 

#### Tradeoffs

#### Further