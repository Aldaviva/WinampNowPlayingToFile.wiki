Winamp supports plugins to extend its functionality, and WinampNowPlayingToFile is one such Winamp plugin. In addition, WinampNowPlayingToFile also allows its functionality to in turn be extended with its own plugins.

These WinampNowPlayingToFile plugins take the form of .NET DLLs that implement an interface from a shared library and are located in the `<Winamp installation directory>\plugins\WinampNowPlayingToFile\` directory.

## Prerequisites
- .NET development environment, such as any one of
    - [Visual Studio Community Edition](https://visualstudio.microsoft.com/vs/community/) with .NET Desktop Development workload
    - [Visual Studio Code](https://code.visualstudio.com/Download) with the [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) extension
    - [JetBrains Rider](https://www.jetbrains.com/rider/download/)
    - [.NET SDK](https://dotnet.microsoft.com/en-us/download) and a text editor

## Sample plugin
The sample [ScreensaverChanger](https://github.com/Aldaviva/WinampNowPlayingToFile/tree/master/ScreensaverPlugin) plugin sets the Windows screensaver to My Pictures Slideshow while Winamp is playing, so I can see the album art this plugin extracted. Otherwise, when Winamp is not playing and there is no album art to show, it sets the screensaver back to Mystify.

## Creating a plugin
1. Create a new C# library project, targeting .NET Framework 4.7.2.
2. Declare a dependency on the [`WinampNowPlayingToFile.Abstractions`](https://www.nuget.org/packages/WinampNowPlayingToFile.Abstractions/) package.

> [!WARNING]  
> Make sure to set the `ExcludeAssets` attribute of the `WinampNowPlayingToFile.Abstractions` `PackageReference` to `runtime`, otherwise WinampNowPlayingToFile could load two different copies of that library, which would prevent it from discovering or loading your plugin.

|📄 MyPlugin.csproj|
|-|
```xml
<Project Sdk="Microsoft.NET.Sdk">

    <PropertyGroup>
        <TargetFramework>net472</TargetFramework>
        <AssemblyName>WinampNowPlayingToFile.Plugins.$(MSBuildProjectName)</AssemblyName>
        <RootNamespace>$(AssemblyName)</RootNamespace>
        <Nullable>enable</Nullable>
        <ImplicitUsings>enable</ImplicitUsings>
        <LangVersion>latest</LangVersion>
        <Authors>My Name</Authors>
        <Copyright>© 2026 $(Authors)</Copyright>
        <Company>$(Authors)</Company>
        <DebugType>embedded</DebugType>
        <EnableDynamicLoading>true</EnableDynamicLoading>
    </PropertyGroup>

    <ItemGroup>
        <PackageReference Include="WinampNowPlayingToFile.Abstractions" Version="0.0.1" ExcludeAssets="runtime" />
    </ItemGroup>

</Project>
```
3. Create a class that implements the [`IWinampNowPlayingToFilePlugin`](https://github.com/Aldaviva/WinampNowPlayingToFile/blob/master/Abstractions/Plugins/WinampNowPlayingToFilePlugin.cs) interface.
4. Provide your custom logic to run when the Winamp playback status or song changes in the `OnSongUpdated(Song?, Status)` method.
5. Optionally provide process-lifetime initialization and cleanup logic in the class' constructor and [`IDisposable.Dispose`](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable.dispose?view=netframework-4.7.2) methods, respectively.

|📄 MyPlugin.cs|
|-|
```cs
using WinampNowPlayingToFile.Data;

namespace WinampNowPlayingToFile.Plugins.MyPlugin;

public class MyPlugin: IWinampNowPlayingToFilePlugin, IDisposable {

    public MyPlugin() {
        // optional initialization logic when Winamp launches
    }

    public void OnSongUpdated(Song? currentSong, Status playbackStatus) {
        // logic when song or playback status changes
    }

    public void Dispose() {
        // optional cleanup logic when Winamp exits
    }

}
```

## Deploying a plugin
1. [Compile](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-publish) the project.
   ```ps1
   dotnet publish
   ```
1. Exit Winamp.
1. Copy the DLLs (such as `WinampNowPlayingToFile.Plugins.MyPlugin.dll`) and other required files from `bin\Debug\net472\publish\` to `%ProgramFiles(x86)%\Winamp\plugins\WinampNowPlayingToFile\`, which you will have to create if it doesn't already exist.
1. Start Winamp.

## Debugging a plugin
You can debug WinampNowPlayingToFile and its plugins in Visual Studio by clicking Debug › Attach to Process… and choosing `Winamp.exe`.