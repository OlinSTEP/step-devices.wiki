## How does it work?
CMake is a build tool that can automatically create Makefiles that can be used to run terminal commands to compile files into executables. Usually compiling files requires running a lot of long and confusing commands. What makes CMake so awesome is that you can configure CMake so it knows about all those confusing commands and then it runs them for you and you don't have to ever type them in again.

## How is our project structured?

A superbuild structure is a standard way of arranging a CMake project. According to Craig Scott, author of *Professional CMake*,

> One of the most important decisions is whether a project should be structured as a superbuild or as a regular project... The decision largely comes down to how the project wants to treat its dependencies and whether there is a desire and opportunity to absorb them directly or keep them isolated in their own sub-builds. 
>
> Where dependencies do not use CMake as their build system, a superbuild tends to be the preferred structure. This treats each dependency as its own separate build, with the main project directing the overall sequence and the way details are passed from one dependency’s build to another. Each separate build is added to the main build using `ExternalProject`. 

Originally we really wanted to use a superbuild for our project because there were A LOT of dependencies that this project was going to have. However, we found that it was much easier to include these dependencies using the `FetchContent` tool and specify how to build/include the projects ourselves. This was mostly because a lot of the libraries we want to use just include headers and it seems to be much easier to include these kind of libraries using the `FetchContent` tool rather than the `ExternalProject` tool.

As a result, we were stuck with using a nonsuperbuild. "Stuck" might also be a harsh word. It has turned out to be a great option for us. Let's take a look at the project structure.

```
step-devices
├── CMakeLists.txt
├── cmake
│   ├── arm-none-eabi-gcc.cmake
│   ├── stm32wb55xx.cmake
│   ├── stm32cubewb_setup.cmake
│   ├── stm32cubewb_files.cmake
│   └── README.md
├── dependencies
│   ├── CMakeLists.txt
│   └── stm32cubewb
│       └── CMakeLists.txt
├── projects
│   ├── blinky
│   │   ├── config
│   │   ├── inc
│   │   ├── src
│   │   │   └── main.c
│   │   ├── CMakeLists.txt
│   │   └── README.md
│   └── README.md
└── README.md
```

In the top-level `CMakeLists.txt` we outline everything in the project using a structure suggested by Craig Scott.

## A generic overview of the non-superbuild structure (Craig Scott)
> ### Preamble
> This includes the most basic setup, such as the calls to cmake_minimum_required() and project(). It may also include some use of the FetchContent module to bring in things like toolchain files and CMake helper repositories. This section should typically be quite short.
> ### Project wide setup
> This high level section would do things like set some global properties and default variables, perhaps define some build options in the CMake cache and may include a small amount of logic to work out some things needed by the whole build. Setting default language standards, build types and various search paths is common in this section.
> ### Dependencies
> Bring in external dependencies so that they are available to the rest of the project. Rather than defining these in the top level CMakeLists.txt file, putting them in a dedicated directory is Cleaner and has robustness advantages.
> ### Main build targets
>This section should ideally just be one or more add_subdirectory() calls.
> ### Tests
> While unit tests may be embedded within the same directory structure as the main sources, integration tests may sit outside of this in their own separate area. These would be added after the main build targets.
> ### Packaging
> This should generally be the last thing the project defines, again ideally in its own subdirectory to help keep the top level uncluttered.

## A detailed explanation of structures unique to the STEP repository

### cmake
The `cmake` folder is where we store all of our cmake modules. This includes a module that defines all the CMake variables required to use arm-gcc. It is not common to store the toolchain file in the `cmake` directory but it felt like a good place for it to be for now. We may change this later. It also includes modules which define a function that adds source files from the STM32CubeWB repository to a desired cmake target.

### dependencies
The `dependencies` folder includes all the external libraries we use. Each external library gets its own subdirectory. Inside of each subdirectory is a single `CMakeLists.txt` file which explains how to build the library and specifies the targets we'll be using from that library in our project. One question you may be asking is, "why does each dependency get its own subdirectory? Each subdirectory only has one file. Wouldn't it be easier to give all those files unique names and keep them in the same directory? It would be so much easier to navigate through all of them!" The reason each dependency gets its own subdirectory is that CMake defines variable scope based on the folder it is defined in. By putting each dependency in a separate folder we are ensuring any variables used by one library don't bleed into another library and accidentally affect the way it's compiled.

### projects
The `projects` folder is where the magic happens. That's where all of our "in-developement" projects go. This is the code we as a STEP class are writing will be. Each project gets its own folder. Inside each project folder is a `CMakeLists.txt` that specifies what are the source files that are a part of this project and what libraries need to be linked to this project in order to properly compile it. I'd recommend looking at the existing `CMakeLists.txt` in the `blinky` folder for a good example of how that works.

## So you wanna build the blinky sketch...
Here's how!


### 1. Build the cmake files

Create a new directory for the cmake files and `cd` into that directory.

```
mkdir build
cd build
```

Once you're inside the build folder run the following cmake command to get everything setup.

```
cmake ..
```

### 2. Compile the project

Inside the `build` directory run the `make` command.

```
make
```

### 3. Celebrate

You've done it! At this point you should have (hopefully) successfully compiled blinky without any issue! The compiled executable should be located in the `build/projects/blinky` directory.

## Adding a new project to the repository

To add a new project to the STEP repository first make a new folder in the `projects` directory for your project.
```
mkdir projects/[NAME OF YOUR PROJECT]
```

Then make a `CMakeLists.txt` file in that folder to instruct CMake how it should compile your project. An example `CMakeLists.txt` file is shown below.

```cmake
include(stm32cubewb_setup)
get_filename_component(project_name ${CMAKE_CURRENT_LIST_DIR} NAME)

# collect all of the source files
file(GLOB_RECURSE C_SOURCE
    src/*.c
)

file(GLOB_RECUSE C_INCLUDE
    inc/*.h
)

# specify a target for CMake to compile
add_executable({project_name}.elf)

stm32cubewb_setup(${project_name}.elf [LIST STM32CubeWB COMPONENTS]

target_sources(${project_name}.elf
    PUBLIC ${CMAKE_CURRENT_LIST_DIR}/inc
    PUBLIC ${CMAKE_CURRENT_LIST_DIR}/config
)

add_custom_target(${project_name}.bin ALL
    COMMAND ${CMAKE_OBJCOPY} -O binary -S ${project_name}.elf ${project_name}.bin
    DEPENDS ${project_name}.elf
)
```

Now you're ready to compile your project! Easy as that! Check out the [So you wanna build the blinky sketch...](Build-Systems-and-the-Joys-of-CMake/#so-you-wanna-build-the-blinky-sketch) for instructions on how to compile your project. Just replace `blinky` with the name of your project folder.