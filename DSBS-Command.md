## DSBS Command options
```
./dsbs -op=[build/clean] -s=[solution file] -p=[project name] -v -h
```
or 

```
dsbs -op=[build/clean] -s=[solution file] -p=[project name] -v -h
```
DSBS command has a number of options or flags to be aware of and they are...

### Options or Flags for DSBS Command
* **-op** ~ This option specifies which operation dsbs will execute. There are only 2 operation currently and they are "build" and "clean." Note I'll talk about -op flag further down in the article. 
* **-s** ~ This flag allows for the user to select a different solution file from the current directory. If not used dsbs assumes the solution file to be "solution.json" (read more about solution files [here](https://github.com/aod6060/dsbs/wiki/solution.json-files) ).
* **-p** ~ This flag allows for the user to focus on an individual project from the solution. If not used dsbs assumes the entire solution
* **-v** ~ This flag print the version of dsbs, solution file, and profile file. If this is specified it won't build or clean any solution and will early exit from the application.
* **-h** ~ This flag prints the help information for the dsbs command. Just line -v it won't build or clean any solution just early exit from the application.

### Default values for DSBS Command
If DSBS command is called like so "./dsbs" on Linux or "dsbs" on Windows here are the defaults that will be executed unless -v or -h is specifed.
* **-op=build**
* **-s=solution.json**
* **-p=**

### The -op flag
This flag specifies what DSBS command will do for now it will only take "build" or "clean".
* **build** ~ This will build the solution or individual project depending on what flags are specified. 
* **clean** ~ This will clean the solution or individual project depending on what flags are specified. 