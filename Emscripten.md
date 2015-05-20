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

    cd podicus/private/emscripten
    emcc main.c -o pi.js --pre-js pre.js --post-js post.js
