# Getting clang-tidy working on Windows with VSCode

## Pre-requisites

Clone and update the project and submodules.
Follow the building instructions for VSCode and Windows.

Make sure you update the following on your computer (add to path when asked and use x64)
* Python
* CMake
* VSCode
* Visual studio installer
* LLVM

## Steps

In order to make sure that msvc will be found properly, Find and open the terminal for `x64 Native Tools Command Prompt for VS 2022`.

![image](https://github.com/user-attachments/assets/dc36d454-7701-43e9-8f6a-054fb0e85178)

Navigate to your project directory. You can also do your git commands in this terminal if you want.
Type `code .` to launch vscode in the current directory

Install the cmake Tools and clangd extensions and uninstall or disable the Microsoft C++ extension if it's installed. You may have to restart VSCode.

![image](https://github.com/user-attachments/assets/0757d730-5c35-49d9-9e22-917239e05c60)
![image](https://github.com/user-attachments/assets/35518ed5-e75e-4454-a5e4-4a90709b866e)
![image](https://github.com/user-attachments/assets/4251a801-44ec-4f80-8f61-b4f9974419de)

In your cmake configuration choose the `ninja multi-config` profile

![image](https://github.com/user-attachments/assets/d7a44e87-4942-47a1-8695-e175db002188)

Configure the project and wait for it to complete in `OUTPUT`

```
[cmake] -- Configuring done (13.2s)
[cmake] -- Generating done (0.6s)
[cmake] -- Build files have been written to: ***/openblack/cmake-build-presets/ninja-multi-vcpkg
```

Now open `cmake-build-presets\ninja-multi-vcpkg\CMakeCache.txt`

![image](https://github.com/user-attachments/assets/08a45aa5-658c-4228-94cc-6aac0ba14d51)

Find `CMAKE_EXPORT_COMPILE_COMMANDS` and set it to `ON`, then reconfigure
```cmake
//Enable/Disable output of compile commands during generation.
CMAKE_EXPORT_COMPILE_COMMANDS:BOOL=ON
```

You will now have a new file `cmake-build-presets\ninja-multi-config\compile_commands.json`. Copy that to the root of the project.

At this point, you should see the clangd server go from idle to indexing.

![image](https://github.com/user-attachments/assets/e2a5de7f-cc64-4d97-b564-2ac600a0a18e)

If it doesn't, try making a clang-tidy violation such as removing `&` from a `auto&` or adding a comment with only `// TODO`, then press `F1` and restart the clangd server.

![image](https://github.com/user-attachments/assets/cdee5822-5f98-42c8-b1fe-a5acafaa63d1)

Once it's done indexing, you will see violations highlighted in vscode.

![image](https://github.com/user-attachments/assets/74cab4ee-6390-44dd-9109-a98a38729eab)

You also get way better and faster intellisense

![image](https://github.com/user-attachments/assets/d3dc80e8-c753-40f7-b199-dc138bd7e0ce)
![image](https://github.com/user-attachments/assets/13c48a4b-12a9-44d2-9b73-8efa4d27794c)

You can also run clang-tidy directly from the terminal.
```psh
clang-tidy.exe .\test\camera\test_camera.cpp
```
