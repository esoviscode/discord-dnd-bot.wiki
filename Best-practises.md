# Project structure best practises
## Repository organisation
In the root of the repository there should be some files and directories like:
* README (brief description of application)
* LICENSE (not obligatory but recommended)
* git specific files (like .gitingore)
* entry point (described below)
* documentation
* tests
* requierments (it should specify dependencies required to contribute to the project)

### Entry point
Entry point is the main python file (starting point) of our application, it should be in the root of the repository or in some well-known place which people who have never seen this project can easily find.

### Packages
All of the other python files should be organised in packages. Package is a directory that contains logically linked modules. In case of our application, good examples of packages could be:
* gui, which contains GUI module with classes and functions providing interface
* database, which contains modules related to databases
* bot which contains modules with classes and funtionalities regarding bot activities

Each package should contain \_\_init\_\_.py file. It is implicitly executed while importing the package. It can be empty (it is generally considered a good practise) or it can have some code which will help with importing deeply nested submodules.

## Links
1. https://www.youtube.com/watch?v=e9yMYdnSlUA

Provides an example of \_\_init\_\_.py code and some best practises with organising imports.


2. https://docs.python-guide.org/writing/structure/

Shows slightly different project structure (especially regarding entry point) and provides some coding style best practises.
