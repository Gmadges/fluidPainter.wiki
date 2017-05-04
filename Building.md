### Dependencies

| Name | Version |
| ---- | --------- |
| [Emscripten](https://kripken.github.io/)      | 1.35.0 |
| [Nodejs](https://nodejs.org/)                 | >= v4.1.1 |
| [gnu make](https://www.gnu.org/software/make/)| 3.82 |
| [npm](https://www.npmjs.com/)                 | 2.14.4 |
| [python(optional)](https://www.python.org/)   | 2.7 |


Getting and Building the Code
-----------------------------
[[https://github.com/Gmadges/fluidPainter/blob/master/img/build.png|alt=octocat]]
### 1. Clone the repo:

```bash
$ git clone https://github.com/Gmadges/fluidPainter
```

### 2. Download packages:
```bash
$ cd fluidPainter
$ npm install
```

### 3. Building

#### Using Build tools 

```bash
$ npm run build
```
This will build all and serve on localhost:3000.
It will also look for changes made and rebuild and refresh accordingly.

#### Manually Building

There are 2 Steps to build the project "manually".
Building the typescript and the Emscripten.

##### Typescript
Install typescript globally so we can call it easier
```bash
$ npm install -g typescript
```
To build
```bash
$ tsc
```
Or just run:
```bash
$ npm run build-ts
```

##### Emscripten
```bash
$ make clean
$ make
```
The "make clean" command is important if any changes have occured to data that will be packaged up(shaders, textures).

Installing Emscripten at University
-----------------------------

This guide is specific to building emscripten on the Bournemouth University machines.

#### Emscripten
Download the emsdk from [here.](https://kripken.github.io/emscripten-site/dsocs/getting_started/downloads.html)
Extract this to a directory of your choice(I put mine in home).
```bash
# navigate to the axtracted file in the terminal. Mine was in home.
$ cd ~/emsdk-portable

# Fetch the latest registry of available tools.
$ ./emsdk update

# Download and install the versions we want
# This can take a while
$ ./emsdk install emscripten-1.35.0 clang-tag-e1.35.0-64bits

# Make the SDK "active"
$ ./emsdk activate emscripten-1.35.0 clang-tag-e1.35.0-64bit

# Set the current Emscripten path on Linux/Mac OS X
$ source ./emsdk_env.sh
```
We should now have emscripten, node & npm in our PATH.
Now follow the [Getting and Building the Code](#getting-and-building-the-code) guide to build the project. 




