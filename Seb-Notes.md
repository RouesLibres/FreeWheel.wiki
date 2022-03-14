# Seb's Notes

## Command-Line Arguments

Some of the command-line arguments are documented on [this page](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/CommandLineArguments).

When running the game (client or server), Unreal will use data from one of the `<ProjectRoot>/Saved/Cooked/<Configuration>` folders. If you want to debug a packaged build, you can use the `-BaseDir="<ProjectRoot>/Saved/StagedBuilds/<Configuration>/<Project>/Binaries/<Platform>"` command line option.

The `-log` command line argument will output the log in a console window, this is especially useful for dedicated server builds.

## Adding Build Configurations

This is done by having `<MyProject>Client.Target.cs` (with `TargetType.Client`) and|or `<MyProject>Server.Target.cs` (with `TargetType.Server`) alongside the `<MyProject>.Target.cs`. Then after re-generating the Visual Studio project files the new configurations will be available.

## Linux Server on WSL

The server will not be accessible using the default `127.0.0.1` address. Use `wsl hostname -I` in a command prompt while WSL is running to know the current IP (you can also use `ifconfig` on the WSL prompt). This is the one you can use to `open <wsl_ip>` on the in-game console of client to connect to the server.

## Useful Objects and Functions

* `GEngine::AddOnScreenDebugMessage()` - Similar to DebugDisplay
* `CreateDefaultSubobject<T>()` - Constructor time object creation
* `UWorld::SpawnActor<T>()` - Run-time spawning
* `UWorld::GetGameState<T>()` - Access to the current game state (if any)
* `AGameStateBase::GetServerWorldTimeSeconds()` - Server synchronized time since the start of the session
* `UGameplayStatics::GetPlayerController()` - Retrieve a player controller

## Session Join Steps

* Client sends a connect request.
* Server accepts and send the current map.
* Client loads the map, server waits.
* Server will call `AGameMode::PreLogin()` once the client reports that map loading is completed. The game mode can reject the connection.
* Server will call `AGameMode::Login()`. This will create a player controller and replicate it to the client, `BeginPlay()` will be invoked but it's not yet safe to call RPCs.
* Server will call `AGameMode::PostLogin()`, client is now ready, RPCs are allowed.

## UnrealBuildTool

The build configuration override file can be found at `%APPDATA%/Unreal Engine/UnrealBuildTool/BuildConfiguration.xml`.

Use:

```xml
<BuildConfiguration>
  <bAllowXGE>false</bAllowXGE>
</BuildConfiguration>
```

To disable Incredibuild.
