# Adding Source Files

If you add a new source file, you'll have to let the Make build system know about it.

## Adding .c files

### Adding a .c file with no prerequisite headers
There is an generic target for building any .c files that don't rely on project headers, so they are simpler to add.
* In `config.mk` find this line: 
```
OBJ = $(BLD)/main.o $(BLD)/version.o $(BLD)/data.o
```
* Add an object file corresponding to your c file, e.g. 
```
OBJ = $(BLD)/main.o $(BLD)/version.o $(BLD)/data.o $(BLD)/new.o

```

### Adding a .c file that relies on headers within the project
Additional steps are needed if the C file includes any headers within your project that might change later. However, you don't need to do anything more just from including things like library headers that are outside your project.  

You'll first need to follow the section above first and then add a new makefile target that lists your
header file as a prerequisite.  

* Find the section labeled with the comment `#Specific rules`
* Add a new line that targets an object file and lists the .c and .h files as prerequisites. e.g.

```
$(BLD)/new.o : $(SRC)/new.c $(SRC)/new.h
```
* Now at the end of that new line, add `| mkdirs`, this ensures that you never try to build files into the build directory if it doesn't exist yet.
```
$(BLD)/new.o : $(SRC)/new.c $(SRC)/new.h | mkdirs
```

## Adding a Blueprint (.blp) file

