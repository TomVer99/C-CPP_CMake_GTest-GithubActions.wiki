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

### Building

#### Command line

#### VSCode
