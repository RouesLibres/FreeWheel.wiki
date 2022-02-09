# Programmer Setup

## Visual Studio

At the moment, UE5 has native options for with both Visual Studio 2017 and 2019. But on their main branch, they dropped support for 2017 and added 2022. The safe bet for now is to go with Visual Studio 2019. I also tested with 2022, but if you do so, make sure to install the 2019 toolchain so you can use everything as-is.

## Unreal

Here are some useful links related to get started with Unreal:

* [Installing Unreal Engine](https://docs.unrealengine.com/4.27/en-US/Basics/InstallingUnrealEngine/)
* [Setting Up Visual Studio for Unreal Engine](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/DevelopmentSetup/VisualStudioSetup/)
* [Unreal Engine 5 Early Access Documentation](https://docs.unrealengine.com/5.0/en-US/)
* [Programming with C++](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/)
* [Epic's Coding Standards](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/DevelopmentSetup/CodingStandard/)

Quick reference:

* [UCLASS() Specifiers](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/GameplayArchitecture/Classes/Specifiers/)
* [USTRUCT() Specifiers](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/GameplayArchitecture/Structs/Specifiers/)
* [UPROPERTY() Specifiers](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/GameplayArchitecture/Properties/Specifiers/)
* [UFUNCTION() Specifiers](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/GameplayArchitecture/Functions/Specifiers/)
* [String Handling](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/StringHandling/)

## Cross-Compiling for Linux

The [Cross-Compiling for Linux](https://docs.unrealengine.com/4.27/en-US/SharingAndReleasing/Linux/GettingStarted/) page has download links for the Clang toolchain that's used by Unreal. The UE5 Early Access 2 code is currently using `v17 (clang-10.0.1-based)` so that's the one you need to install. If you have multiple versions, just make sure that `LINUX_MULTIARCH_ROOT` points to the right root while using Unreal.

Once the Clang toolchain is installed, you'll have to `GenerateProjectFiles` on the Unreal source and build the editor. This will give you access to Linux when selecting the supported platforms of your projects. Once you add Linux, make sure to right-click on the `.uproject` and do `Generate Visual Studio project files` so the Linux targets are added.

## Using FASTBuild

Unless you are working on a small project or isolated module, it's preferable to use a distributed compilation method when building Unreal code. At Epic they are running Incredibuild (also called XGE in the *UnrealBuildTool*), but there's a free alternative that's easy to setup; [FASTBuild](https://www.fastbuild.org/). However the official FBuild release doesn't work with the Unreal code so we need to use a [fork](https://github.com/VicentChen/fastbuild-ue4.26.2) made for UE 4.26 that works perfectly with UE5 Early Access 2. Follow the instructions on the readme page to build it and keep in mind that:

* It's meant to be running in a `x64 Native Tools Command Prompt for VS 2019`.
* The configuration was made for an older version of VS 2019, so you might have to remove the `'$Root$/msvcp140_atomic_wait.dll' // Required circa 16.8.3 (14.28.29333)` line from `<FASTBuildRepo>\External\SDK\VisualStudio\VS2019.bff` since this file doesn't exist anymore.
* This will generate `<FASTBuildRepo>\tmp\x64-Release\Tools\FBuild\FBuild\FBuild.exe` and `<FASTBuildRepo>\tmp\x64-Release\Tools\FBuild\FBuildWorker\FBuildWorker.exe` that you can now copy to the `<UnrealSource>\Engine\Extras\ThirdPartyNotUE\FASTBuild\Win64` folder.

The UnrealBuildTool is using the **FASTBUILD_BROKERAGE_PATH** environment variables to detect if FASTBuild is available and should be enabled for compilation (for example `\\server\some_share\FASTBuildBroker`). This is the same environment variable that's required for `FBuildWorker.exe` to help other people compile their code.

It is also possible to set **FASTBUILD_CACHE_PATH** to point to a local or shared location so that FASTBuild can use it for caching compilation results.

You need to (re)generate the Visual Studio project files and you'll be using FASTBuild to compile.
