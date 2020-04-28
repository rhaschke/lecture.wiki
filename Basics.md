# Project Management
## Motivation
- organize your work in a project
  - define tasks
  - define milestones
  - track bugs
- documentation: wiki
  - specifications
  - development history
- http://www.redmine.org

## CITEC redmine
- https://projects.cit-ec.uni-bielefeld.de
- accessible from with Uni Bielefeld only
- use VPN ([TechFak](http://wiki.techfak.net/vpn) or [HRZ](http://wiki.fachschaft.techfak.uni-bielefeld.de/N%C3%BCtzliches/UNI-Internet#vpnc4linux)) to connect from outside

## Configuring a project: Settings
- Overview: describe your project to the world
- Modules: choose redmine modules to be used
- Members: project members and their roles
- Versions: define target versions / milestones for your project
  issues can be associated to those milestones
- Issue categories and associated assignees
- Repositories: create git or subversion repo(s) hosted by redmine
  permissions are derived from project permissions
  - reporter can read
  - developer can read + write
  - manager can configure redmine
  - coordinate can create sub projects

## Creating issues: New issue
- Choose the type: bug, feature, meeting, task, to-do, etc.
- Specify the Subject
- Describe the issue
- Choose Status, Priority, Assignee
- Assign parent task
- Define deadline and estimated workload

## Project Managment
- [Activity](https://code.cor-lab.org/projects/rsb/activity): monitor project development history
- [Roadmap](https://code.cor-lab.org/projects/rsb/roadmap): list issues sorted by associated version / milestone
- [Issues](https://code.cor-lab.org/projects/rsb/issues): list issues in table view
- [Gantt](https://code.cor-lab.org/projects/rsb/issues/gantt): list issues in calender view, grouped by milestones
- News: announce new, latest ones will show up on overview page
- Wiki
- Repository

# Integrated Development Environment (IDE)
## Requirements
### code handling
- syntax highlighting
- code completion
  (context-sepcific)
- code navigation
  - finding files
  - finding definitions
  - folding
- version control

### development
- project config management
- compiling from editor
  - navigation to errors
  - online syntax checking
- integrated debugging
  - set + visualize breakpoints
  - evaluate expressions
- code coverage analysis
- profiling
## Options
- kate
- qtcreator
- Visual Studio code
- geany
- NetBeans
- eclipse
- emacs cedet+ecb
- vim / gvim

## Comparison
|                 | kate | qtcreator | geany | emacs | gvim |
|-----------------|------|-----------|-------|-------|------|
| highlighting    | x    | x         | x     | x     | x    |
| completion      |      | x         | (x)   | p     | p    |
| file browser    | x    | x         | x     | p     | p    |
| methods browser |      | x         | x     | p     | p    |
| folding         | x    | x         | x     | p     | p    |
| refactoring     |      | x         |       |       | p    |
| project mgmt    |      | x         | x     | p     | ?    |
| version control |      | x         | p     | p     | p    |
| compilation     |      | x         | x     | x     | p    |
| syntax check    |      | x         |       | p     |      |
| debugging       |      | x         | p     | x     | p    |

## Suggestions
- C/C++: **[Visual Studio code](https://code.visualstudio.com)**, **[qtcreator](https://www.qt.io/download-open-source)**, or [clion](https://www.jetbrains.com/pycharm)
  Code is highly customizable via a multitude of plugins.
  qtcreator is highly optimized for C++ development and natively supports Qt's signals+slots.
- python: [pycharm](https://www.jetbrains.com/pycharm)
- Java: eclipse or [IntelliJ IDEA](https://www.jetbrains.com/idea)

## Sanetizers
- accessing bad pointers or stack addresses
  - leads to unpredictable behaviour
  - often will crash your program
- check validity of pointer + stack addresses
  - valgrind: external tool, monitoring all memory allocation + deallocation
    nicely integrated in QtCreator, **but slow**
  -  [AddressSanetizer](https://github.com/google/sanitizers/wiki)
     - augments code during compilation, much faster
     - activate with: `-DCMAKE_CXX_FLAGS="-fsanitize=address -fno-omit-frame-pointer -O1"`
     - disable leak detection: `export ASAN_OPTIONS="detect_leaks=0"`
     - augment existing binaries: `export LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libasan.so`

# CMake
## Overview
- meta-make system
- creates build config for make, Visual Studio, Eclipse, etc.
  (cross-plattform)
- CMakeLists.txt $\rightarrow$ cmake $\rightarrow$ CMakeCache.txt + Makefiles
- powerful scripting language
  - to locate libraries,
  - configure your project
  - catkin (from ROS) builds on top

## Typical CMakeLists.txt
```cmake
cmake_minimum_required (VERSION 3.2)
project (<name> VERSION 0.1 LANGUAGES CXX)

include_directories(src/include)
find_package(Qt5 REQUIRED COMPONENTS Widgets)

add_library(lib${PROJECT_NAME} foo1.cpp foo2.cpp)
add_executable(${PROJECT_NAME} main.cpp bar.cpp)
target_link_libraries(${PROJECT_NAME} lib${PROJECT_NAME})

enable_testing()
add_subdirectory(test)
add_test(testMaster toDo)
```

## Resources
- [CMake - Introduction and best practices](http://www.slideshare.net/DanielPfeifer1/cmake-48475415)
- [Tutorial](https://cmake.org/cmake-tutorial/)
- [Documentation](https://cmake.org/cmake/help/v3.2/index.html)

# vdemo
## Motivation
- start, stop, monitor, inspect processes
  ... in a multi-machine environment
  ... from a central place
- common interface to start / stop components
- `shell` + `tcltk` based scripting
- one `ssh` connection to each host machine
  - remote shell invocation
  - launching X windows on local or remote machine
- `screen` to hide/show processes

## Example
![screenshot vdemo](vdemo.png)

## example `component_script`

```bash
function component {
   # switch on lights
   dmxGui $ON --no-gui
   read
}

function on_stop {
   # switch off lights
   dmxGui -c M0 --no-gui
}

source "$VDEMO_root/vdemo_standard_component_suffix.sh"
```

## [component script functions](https://code.cor-lab.org/projects/vdemo/wiki#Component-Functions)
- `component`: start a component
- `stop_component`
- `on_stop`: called after stopping
- [`on_check`](https://code.cor-lab.org/projects/vdemo/wiki#on_check) alive test
  - return 0 (success)

## master demo script
```bash
export VDEMO_demoRoot="${BASH_SOURCE[0]%/*}"
...
export VDEMO_components="\
gefen_matrix,$basepc,-v CFG=$cfgdir/$DEMO_CFG/gefen.conf -L 0 -n:\
$(SPREAD_COMPONENTS $basepc $armpc $handpc $visionpc):\
$(XCF_COMPONENTS $MEDIATOR):\
$SPEECH_COMPONENTS:\
hardware:\
$ROSCORE_COMPONENTS:\
$MOTORHAND_COMPONENTS:"
```

## folder layout of [ni-system-start](http://projects.cit-ec.uni-bielefeld.de/git/agni-grasplab.ni-system-start.git)
- [README.md](https://projects.cit-ec.uni-bielefeld.de/projects/agni-grasplab/repository/revisions/master/entry/README.md)
- generic
  - vdemo
    - components
  - hsm
  - python
  - server
  - postures
- demo
  - vdemo
    - components
