## Welcome to the dsbs wiki!

This wiki will contain documentation for dsbs which includes how to use "dsbs" command as well as how to create a solution.json file. I'll also explain how the version numbers work and add in documentation for creating a new compiler profile (note: this file format will change a lot and is part of the internals). 

To get started with dsbs it will be a good idea to get familiar with [dsbs command](https://github.com/aod6060/dsbs/wiki/DSBS-Command) and then take a look at [solution.json](https://github.com/aod6060/dsbs/wiki/solution.json-files) to get started using dsbs. 

### Advantages of using DSBS
So what are the advantages of using dsbs over other build systems like automake, cmake, premake, etc.
* dsbs is almost fully automatic. basically once you create a [solution.json](https://github.com/aod6060/dsbs/wiki/solution.json-files) you can execute [dsbs command](https://github.com/aod6060/dsbs/wiki/DSBS-Command) and dsbs will build it. 
* using dsbs you don't have to specify any source files only the directories were source files are located at. DSBS will scan the the source you specify and queries every source file in that directory. It even automatically create object lists. [see solution.json for more details](https://github.com/aod6060/dsbs/wiki/solution.json-files).
* dsbs is small. Compared to the other build systems dsbs only has 1 dependency which is [jsoncpp](https://github.com/open-source-parsers/jsoncpp) which is library I'm using to load the json files. For the most part you just need to download [releases](https://github.com/aod6060/dsbs/releases/tag/v1.0.1) and extract the binaries were you project lives in.
* dsbs uses a standard file format not a proprietary one. DSBS uses json for its build scripts which is a well known format. This means most developers should be able to jump right in and create a [solution.json](https://github.com/aod6060/dsbs/wiki/solution.json-files) relatively easily.

### Disadvantages of dsbs
* Its new. I've just got started on dsbs so it lack certain features that other build system have like multi threaded building and depency management (this can be handled with a separate tool).
* Windows build is experimental for now. Windows build does work, however, its a bit janky because it requires a ton of dll files. I'm going to figure out a solution for this down the line.
* Lack of testing. Currently there is know way to allow for unit testing. I'll add this feature down the line. 

If I can think of more advantages of disadvantages for dsbs I'll list them here...

### Philosophy of DSBS
DSBS is pretty much was develop for one purpose to enhance developer productivity. A build system should be there to help a developer with the creation of their project not to be a hindrance. Makesfiles which has been the main tool for developing software for years is a rather verbose format which a developer need to specify everything including what compilers they are using, source files, object files, include locations, library locations, libraries, etc. The problem with this is that it is a rather time consuming task were the developer should be focused on creating the solution/project at hand. The developer should be focusing on creating there application and not being hindered by creating a build script. That is why created DSBS. DSBS goal is to be very strait forward with no BS. Basically you specify were the source, object files, final binaries, and libraries location and DSBS does the rest. You should only add stuff to DSBS solution.json file if you need to not every time you add a new piece of source code your source folder. This process should be automatic. Hopefully DSBS will be useful in your endeavors. 

### DSBS Future plans
There are a number of features I want DSBS to have in the future. So here is a feature road map.
* Multi-Threaded building basically make use of all those powerful cores the CPU has to offer
* Better Logging... I want to print to the terminal and file so it will easier to debug errors.
* Solution level include-dirs and lib-dirs. Basically I want to allow for [solution.json](https://github.com/aod6060/dsbs/wiki/solution.json-files) level includes and lib which should make it easier to manage these directories.
* Tree based source and object file compilation. If I complete this then the user won't have to worry about multi directories at all and only focus on the root directory were the source and object files live. 
* Package Manager Dependency system. This will most likely be a separate tool. It will most likely auto create .deb files, flatpacks, and window installers. I believe a tool should have a single purpose. DSBS is a build system so this future package mange application will most likely be DSPM just to keep the naming convention. 
* Way more language and platform support. I want to not just use c/c++ but java, c#, go, rust, zip, and other compiled languages.

### What will this wiki contain
This wiki will contain documentation for dsbs command, tutorials for using dsbs in both Linux and Windows. Tutorial for creating profile files. How to use libdsbs.a to integrate into your text editor to make a small IDE out of it. My goal for this wiki is to help other users and myself with DSBS. I'm getting older and I have memory problem so having some good documentation lying around is a good idea. That is the whole point of this wiki. 

### License
DSBS is using the good old MIT license which is a license I have used for years. I don't care if your a advocate for FOSS, Company, or just a simple hobbyist like myself. Feel free to use the build system and I hope its useful for whatever your working on. Heck you can even dissect if you can read through my questionably looking source code.

Copyright © 2023 <copyright aod6060>

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
