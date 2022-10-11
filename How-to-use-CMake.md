## Files

### Adding files

#### Existing directories

When creating new files in an existing directory you only need to edit the `CMakeLists.txt` present in that directory.

Depending on what type of file you want to add you will need to edit one of two variables. Either you will have to edit the `Headers` variable or the `Sources` variable.

Then it is as simple as adding your file name + extension (.c / .cpp / .h / .hpp) to the variable.

Old situation:

```CMake
set(Headers
    example.hpp
)
```

New situation:

```CMake
set(Headers
    example.hpp
    myNewFile.hpp
)
```

#### New directories

When creating a new directory you will have to edit the `CMakeLists.txt` in the directory above the new one and make a new `CMakeLists.txt` within the new directory.

The `CMakeLists.txt` should follow this template:

```CMake
cmake_minimum_required(VERSION ${CMakeMinimumVersion})

set(Headers
    your headers here
)

set(Sources
    your sources here
)

add_library(your_lib_name_here STATIC ${Sources} ${Headers})
```

The CMake above the new directory should contain the following:

Let CMake know that there is another directory to be used:

```CMake
add_subdirectory(directory name here)
```

Tell CMake that the add_library/add_executable knows that there is a library it should know about:

```CMake
target_link_libraries(name_of_thing_to_add_your_lib_to your_lib_name_here)
```

The name of `name_of_thing_to_add_your_lib_to` can be determined by looking in the CMake you are already working in. If it is set up according to the template conventions there should be at least one of the following two:

```CMake
add_library(lib_name STATIC ${Sources} ${Headers}) 

add_executable(exe_name ${Sources} ${Headers})
```

### Removing files

Removing files is as simple as the [existing directories](https://github.com/TomVer99/C-CPP_CMake_GTest-GithubActions/wiki/How-to-use-CMake/_edit#existing-directories) chapter but in reverse. If you want to remove a directory, you can perform the steps of the [new directories](https://github.com/TomVer99/C-CPP_CMake_GTest-GithubActions/wiki/How-to-use-CMake/_edit#new-directories) chapter also in reverse.

## Running / Testing

### Changing program names

The template has 2 build targets. Each build target's name is derived from the name given by the user. This is done by postfixing the name given by the user with either `_Run` or `_Test`.

To change the name you need to edit the root `CMakeLists.txt`. Here you can find the following line:

```CMake
set(ProjectName CHANGE_ME)
```

`CHANGE_ME` is where you can set your project name.

For example, you want to set the project name to 'HelloWorld':

```CMake
set(ProjectName HelloWorld)
```

Do keep in mind that spaces are not allowed. So 'Hello World' is not a valid project name.

#### Changing target names

Below the above-mentioned line, there are two more lines.

```CMake
set(ProjectRunName ${ProjectName}_Run)
set(ProjectTestName ${ProjectName}_Test)
```

These two lines generate the target names for either the program executable or the test executable. To change the target name you can change the second argument.

If you do not want your target names to be named after your project name, you can remove `${ProjectName}` and replace it with your own constant.

If you want to change the postfix, you can edit anything after `${ProjectName}`. Do not have both set to the same value. 

### Building

#### Command line

This method should be applicable on any platform.

Follow these steps to build the project:

Create the build directory.

```console
mkdir ./build/
```

Configure CMake with the specified build type (Debug or Release).

```console
cmake -B ./build/ -DCMAKE_BUILD_TYPE=Debug
```

If you want to run your program as an executable, do the step described below, otherwise do the step bellow that.

Build the specified target with the specified config (Debug or Release).

_Note: `cd ./build/ can be run before the command below. and in that case '--build ./build/' can be left out. (not tested)`_

_Note: keep the config/build type the same across the previous command and this command._

```console
cmake --build ./build/ --target CHANGE_ME --config Debug
```

Run the test executable (using GTest)

```console
cd ./build/
ctest
```

#### VSCode

If CMake tools does not give you a prompt to configure the project upon opening it, you can configure it manually (standard key binds):

```console
Ctrl + Shift + P
```

```console
>cmake: Configure
```

CMake might prompt you to select a compiler when doing this. Select the compiler you wish to use.

After this building is simple.

![image](https://user-images.githubusercontent.com/66320357/195058240-061c751d-baf7-46af-aa9a-9e7124ab8f45.png)

In the above image you can see the 3 buttons you will use (in the UI they are also situated next to each other).

The middle one allows you to set the build target (NAME_Run or NAME_Test).

The left one allows you to build and run the target you selected.

The right one allows you to quickly run tests (GTests).