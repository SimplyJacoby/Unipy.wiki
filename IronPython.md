# Installation
[IronPython](https://ironpython.net/) is an implementation of Python based on [Python.Net](http://pythonnet.github.io/). To install it you are first going to need to install a NuGet package manager into Unity.
## Installing NuGet Package Manager
- [NuGetForUnity](https://github.com/GlitchEnzo/NuGetForUnity)
- Download the latest release [here](https://github.com/GlitchEnzo/NuGetForUnity/releases).
  - Get the .unitypackage
- In Unity, go to Assets > Import Package > Custom Package
- Navigate to the location where you downloaded NuGetForUnity and select the .unitypackage.
- In the top menu bar in Unity you should now see a NuGet dropdown.
## Installing IronPython
- In Unity, navigate to NuGet > Manage NuGet Packages.
- In the window that opens, select `Show All Versions` and `Show Prerelease`.
- Search for ironpython in the search bar.
- Install IronPython version 3.4.0-alpha1 (should be the first result).
  - You can also install IronPython.StdLib if you think you will need it.
- When everything is compiled you might see an error with IronPython.Wpf.dll.
  - Navigate to the Assets > Packages > IronPython.3.4.0-alpha1 > lib > net46 folder and delete IronPython.Wpf.dll. It seems to be unnecessary and fixes the issue.
- You also should go to Edit > Project Settings > Player > Other Settings > Configuration and change the Api Compatibility Level to .Net 4.x to be safe. Apparently there can be some issues using .Net Standard 2.0.
# Using IronPython
## Points of Note
- In NuGet Package Manager, **DO NOT UPDATE** System.Runtime.CompilerServices.Unsafe. Version 4.5.3 works for me, version 5.0.0 does not. I'm not sure why and I'm still looking into it.
## In a C# Script
- Using the `IronPython.Hosting` namespace
- Create the engine
  - `var engine = Python.CreateEngine();`
- Use the engine to run a Python script
  - `dynamic py = engine.ExecuteFile("path/to/file.py");`
- Use py to access variables, methods, classes, etc in the Python script using dot notation
  - See [script.py](https://github.com/SimplyJacoby/Unipy/blob/main/Unipy4/Assets/Python/script.py) and [CallingPython.cs](https://github.com/SimplyJacoby/Unipy/blob/main/Unipy4/Assets/Scripts/CallingPython.cs) for examples of how to do this.
- If you simply want to run the script and don't care about accessing any data, you can skip assigning the variable
  - `engine.ExecuteFile("path/to/file.py");`