[IronPython](https://ironpython.net/) is an implementation of Python based on [Python.Net](http://pythonnet.github.io/).
# Installation
## Installing IronPython
- Download [IronPython.3.4.0-alpha1.zip](https://github.com/IronLanguages/ironpython3/releases/download/v3.4.0-alpha1/IronPython.3.4.0-alpha1.zip)
- Extract the folder to your Unity project in Assets/Plugins. You should now have Assets/Plugins/IronPython.3.4.0-alpha1.
- Download 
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