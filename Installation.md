# How to install the FeatherEngine

Feather engine is installed using a DLL that is exported in the Releases. It is recommended that you use the latest version, as it should have the best features and compatibility, and the Wiki will be updated only for that latest version.

## Step One
Install the DLL from the releases, and make sure you have Dotnet 9.0 or above installed, builds for earlier versions will be available for later versions of the engine.

## Step Two
Create your project, I would recommend VSCode, Visual Studio 2022, or Jetbrains Rider, all of these have free editions that you can use for the project without worrying about having to pay them. Make sure you read the license agreement before you make your project.

## Step Three
Assign the DLL as a dependency, for example, in Rider, you right click the project in the sidebar, it has a c# icon on it, and hover over add, and click reference. Click 'Add From' and select the DLL where you placed it.

## Step Four
at the top of your project, remeber to add
``` CS
using FeatherEngine;
```