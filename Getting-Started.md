Comet is a few things:

* a platform agnostic UI toolkit
* a programming pattern 

Currently the best experience is on macOS with VS Code and building for iOS.

## Pre-Requisites

1. Visual Studio Code
2. .NET Core
3. Platform install
	1. IOS - install the latest version of Xcode and Xamarin.iOS
	2. Android - install the latest version of Xamarin.Android

## To Make Your Ride More Enjoyable

1. Install the Comet Project Templates

Open a terminal and run:

```
dotnet new -i Clancey.Comet.Templates.Multiplatform
```

2. Install the VS Code Extension

Download the [VS Code extension (visx) from here](https://github.com/Clancey/Comet/releases) (expand Assets). To install in VS Code go to the "..." or the command option and select "Install from VISX". Browse for the downloaded VISX and install it.

## Time to Ride!

1. Start a New Project

```
dotnet new comet-app -n RideTheComet
```

2. Open the Project in VS Code

```
code RideTheComet
```

3. Restore the NuGets for your library project and the iOS project. 

VS Code will often prompt you to restore, however you can restore a few other ways.

With VS Code commands:

> Type `SHFT+CMD+P` and type restore to choose the restore command.

With dotnet cli:

```
dotnet restore
```

NOTE: you may need to run this targeting both projects, the library and the iOS, by running it within the iOS folder as well. Alternatively use `msbuild /t:restore`. 

4. Ride the Comet!

Start debugging. With the Comet Debug extension installed you can type `CMD + Return`.

VS Code should have already selected the iOS project as your startup project, and prompt you to select a simulator from your Xcode installation.

Once running, you can make changes to your view code and your app running in the simulator will update in real-time. Any invalid code will either report an error to you in the output window, or may crash the app and require reboot to get going again. So write good code!


