Muad-lib is a cross-platform embedded software library designed to maximize code reuse on resource constrained systems.


The code base is organized into several distinct components to simplify customization.  
### 1.  Common code. 
Code that is not platform specific. Includes library interfaces and as much generic code as possible.  

### 2.  Applications. 
Contains the top level binaries and any application specific functionality. This should generally be kept to a minimum to maximize code reuse.  

### 3.  Platforms. 
Code is ultimately meant to run on a specific processor. Platform code defines that processor and implements any generic library interfaces. For example, common might include a serial interface, but the serial port driver for a specific chip would be implemented here. Platforms can have variants, specified by configs (i.e. xmc4xxx platform can have xmc4500 or xmc4400 variants). Also contains the toolchain definitions  

### 4.  Boards. 
Multiple circuits can utilize the same platform. Applications are built for a specific board, and that board specifies the platform as a set of configs. Boards can also have variants (BOM changes, hardware configuration). 
  
### 5.  Configs. 
Scattered throughout the codebase, these files abstract constants and code configuration from functional code. Configs have .cfg extension, and can be associated with any of the above. Configs specifying platform/board/application variants can be defined by placing them in a sub-directory within their associated component. Variant configs override default configs when specified, allowing minor variants of a program to be created relatively simply.  

### 6.  Tools. 
One-off scripts and helpful bits of code, not a part of the main library or compiled by the build system.  

### 7. Constructs
All of these components come together in "constructs" which define an application/board pair. Example: "appname{appvar1}_boardname{boardvar1}." Constructs are specified either in a file listing valid constructs to build, or on the command line of configure.py which configures the builder.


### File structure:
Muad-lib
* configure.py
* build (structure roughly mirrors source structure)
* src
  * apps
    * appname
      * configvariant1
      * configvariant2
  * common
  * boards
    * boardname
      * configvariant1
      * configvariant2
  * platforms
    * configvariant1
    * configvariant2
* tools
