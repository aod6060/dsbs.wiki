## Solution Files
These are the main files that a user of "dsbs" will be adding to there project to get stuff working. The philosophy with dsbs is that what a user is creating is a solution to a given problem. These solutions basically in a practical since act as containers for 1 to n amount of projects. So a single solution file can contain multiple project that it is managing. 

The other thing to note about solutions files is that you can have multiple of them. For "dsbs" I use 3 separate solutions files each having a specific purpose.
* **solution.json** ~ This basically compiles Linux version of dsbs for distribution.
* **solution.win.json** ~ This basically cross compiles the Windows version of dsbs using mingw cross compiles.
* **solution.test.json** ~ This is used for rapid testing of dsbs when I'm working on it.

The reason why I'm bring this up is to demonstrate the an easy naming convention. solution.json will build if I use "./dsbs" command in the terminal. To call the other I'll have to specify "./dsbs -s=[solution file]" in order to build or clean them. Now the naming convention that I'm using is basically like this "solution.[name].json." You can also inverse it as well if you want to [name].solution.json or name it what ever you want [name].json just as long as you remember that dsbs will by default look for solution.json and not anything else. If you use another name remeber -s= will your best friend here. Now lets get into what an actual solution.json looks like.

***
### Example solution.json
```json 
{
    "type": "solution",
    "version": 2,
    "name": "hello",
    "projects": [
        {
            "name": "hello",
            "type": "executable",
            "profile": "./dsbs-config/profile/gnu/g++.profile.json",
            "bin-dir": "./bin/",
            "sources": [
                {
                    "src-dir": "./src/hello/",
                    "obj-dir": "./obj/hello/"
                }
            ],
            "include-dirs": [],
            "lib-dirs": [],
            "libs": [],
            "compiler-options": [
                "-std=c++17"
            ],
            "archiver-options": [],
            "linker-options": []
        }
    ]
}
```

As seen from this example there are a number of objects inside of a solution.json that a user needs to worry amount. Outside of projects there are...
* **type** ~ This basically is a check to validate if a file is a solution file
* **version** ~ This basically is a check to validate if the solution file is the correct version. Currently version for now will be 2.
* **name** ~ This is the name of the solution the user is currently working with.
* **projects** ~ This basically acts as a contain for the various projects a user is working on.

The projects section pretty much is a container for projects. It can contain [1..n] amount of projects. DSBS for now will build projects in sequence this means if the user has a for example a static library that is needed for a number of executable make sure its the first project in the projects array. As seen from the example a project is complicated to some degree. Here is an explanation of what each of these objects do. 
* **name** ~ This is the name of the project and it will be the name of the executable, static library, shared library, and share dll/import       library name. This is a really import object that needs to be set.
* **type** ~ This basically set the type of project that it is. There are 4 types "executable", "static", "shared", and "share_dll." Each of these will determine the output dsbs will do. I'll explain them further after this section.
* **profile** ~ A profile basically specifies what programming language and compiler the user will be using. Profiles are a very complicated subject because they exist in a different file located in the _./dsbs-config/profile/*_ directory. Right now I'm only supporting C/C++ and only 4 compiler stacks which are "gnu", "clang", "mingw cross compilers", and "mingw32 windows." Down the line I'll support other languages and compilers but for now these are the main ones that are needed to build dsbs I'll elaborate in a different page about creating profiles because they deserve there own page which I'll link here when I'm done with them.
* **bin-dir** ~ This basically set the location were a project will output the final object which could be executable or library. 
* **sources** ~ This specifies the location of the src-dir and obj-dir. As seen it is an array instead of an atomic value because a user might have multiple sources to worry about. A user needs at least one source
* **include-dirs** ~ This is a list of include directories locations. There could be multiple location for headers file and this is were the user will specify them.
* **lib-dirs** ~ Just like include-dirs lib-dirs is a list of locations, however, its a list for library locations. If a user has library locations this is were the user will specify them.
* **libs** ~ This array contains libraries that will linked during the final commands execution. Note: static type because they are an archive file doesn't need to specify any libs because they only require includes. 
* **compiler-options, archiver-options, and linker-options** ~ These arrays allows the user to add optional options to each tool. As seen from the example I specified the c++ langauge version to be c++17. The user can add any compiler option that they want as long as it not -o, -c, -L, -I, etc. These options are automatically used with in the profile.
***
### Type
This section discusses each of the verious project types a project can have starting with.
* **executable** ~ This is basally an executable program or application. Basically .exe file in windows or a runnable file in linux. 
* **static** ~ This creates a static library which depend on what profile the user specified .a or .lib (note: be supported soon).
* **shared** ~ This options is used to create a shared library file. A shared file could be a .so or .dll file. With this option it will
only create the shared library with out an import library.
* **shared_dll** ~ This is similar to "shared" option, however, this one will allow the user to create an import library along side the shared library basically it create .a and .lib with symbols for .so or .dll file. Note: This option is main targetting .dll files.
***
### Linux VS Windows solution.json files
If your using dsbs on windows there are some differences between both platforms the user needs to take note of... Here is an example...

```json
{
    "type": "solution",
    "version": 2,
    "name": "hello",
    "projects": [
        {
            "name": "hello",
            "type": "executable",
            "profile": "dsbs-config\\profile\\mingw\\g++.profile.json",
            "bin-dir": "bin\\",
            "sources": [
                {
                    "src-dir": "src\\hello\\",
                    "obj-dir": "obj\\hello\\"
                }
            ],
            "include-dirs": [],
            "lib-dirs": [],
            "libs": [],
            "compiler-options": [
                "-std=c++17"
            ],
            "archiver-options": [],
            "linker-options": []
        }
    ]
}
```
They main thing the user needs to concern themselves on windows is the fact that directories are handled differently. At the start of a directory on windows omit "./" because windows will freak out. Instead of using "/" for directories use "\\\\" instead. Make sure you have the latest version of mingw32 installed and the location of its binaries are included in window env variable. 