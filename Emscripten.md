# Using Emscripten with Docker

## Installation
Using [cmfatih](https://registry.hub.docker.com/u/cmfatih/emscripten/) repository.

    docker pull cmfatih/emscripten


## Usage
Compile a local file via docker

    docker run -v /`pwd`:/tmp/ cmfatih/emscripten srv/var/emscripten/emcc tmp/<FILENAME> -o tmp/<FILENAME>.js

Example:

    docker run -v /`pwd`:/tmp/ cmfatih/emscripten srv/var/emscripten/emcc tmp/test.cpp -o tmp/test.cpp.js


### Util
Open a basic tty shell in the VM

    docker run -i -t cmfatih/emscripten bin/bash

## Compile with Emscripten

    ./emcc podicus/private/emscripten/main.c -o podicus/private/emscripten/pi.js --pre-js podicus/private/emscripten/pre.js --post-js podicus/private/emscripten/post.js
