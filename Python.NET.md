[Python.NET](http://pythonnet.github.io/)

# Installation
## Installing NuGet Package Manager
- Download the latest NuGetForUnity .unitypackage [here](https://github.com/GlitchEnzo/NuGetForUnity/releases)
- In Unity, go to Assets > Import Package > Custom Package, locate where you downloaded NuGetForUnity, and install it.
- You should now see NuGet in the Unity menu bar.
## Installing Python.NET
- In Unity, go to NuGet > Manage NuGet Packages, select `Show All Versions` and `Show Prerelease`.
- Search for pythonnet.
- Install pythonnet Version 3.0.0-preview2021-05-03.
## Installing Embedded Python
- Download a version of embedded python. I used [latest release for winx64](https://www.python.org/ftp/python/3.9.5/python-3.9.5-embed-amd64.zip)
- In Unity, create a new folder under Assets called StreamingAssets.
- Extract the .zip of your downloaded Python into the StreamingAssets folder.
- To enable pip, download [get-pip.py](https://bootstrap.pypa.io/get-pip.py) and save it in the Python folder (Assets/StreamingAssets/python-3.9.5-embed-amd64)
- Run get-pip.py in command line. First cd into Assets/StreamingAssets/python-3.9.5-embed-amd64, then execute
```
python.exe get-pip.py
```
- Now you can install any module you want with
```
python.exe -m pip install module-name
```
## Final Steps
- You should go to Edit > Project Settings > Player > Other Settings > Configuration and change the Api Compatibility Level to .Net 4.x to be safe. Apparently there can be some issues using .Net Standard 2.0.

# Using Python.NET in Unity
## Python.NET in a C# Script
- In a C# script you will want to include in the Start() method. This locates the Python.Runtime.dll. You will probably want to use the Soft shutdown mode, as it prevents crashes when using certain Python libraries. https://github.com/pythonnet/pythonnet/issues/701
```C#
void Start()
{
    Runtime.PythonDLL = Application.dataPath + "/StreamingAssets/python-3.9.5-embed-amd64/python39.dll";
    PythonEngine.Initialize(mode: ShutdownMode.Soft);
}
```
- You will also want a method for shutting down Python.
```C#
public void OnApplicationQuit()
{
    if (PythonEngine.IsInitialized)
    {
        PythonEngine.Shutdown();
    }
}
```
- You should wrap all of your code in the Py.GIL (Python Global Interpreter Lock) which is a mutex that ensures only one thread has control of the Python interpreter at a time.
```C#
using (Py.GIL())
{

}
```
- One of the first things you will want to do is import sys.
```C#
dynamic sys = PyModule.Import("sys");
```
- Now you can add the path of Python scripts to the Path so that you can import them. In this example, I have script.py in the C:/Users/Jacob Bream/Documents/Biomojo/Unipy/Unipy7/Assets/Python directory.
```C#
sys.path.append(@"C:/Users/Jacob Bream/Documents/Biomojo/Unipy/Unipy7/Assets/Python");
dynamic scope = Py.Import("script");
```
- With the scope variable, you can access variables, methods, classes, etc in the Python script. You will see examples of this in [CallingPython.cs](https://github.com/SimplyJacoby/Unipy/blob/main/Unipy7/Assets/Scripts/CallingPython.cs)

# Limitations
- Currently, haven't figured out a way to get it working with Hololens.
- (MIGHT BE FIXED) When shut down, pythonnet will not fully wipe memory and references. [Related Issue](https://github.com/pythonnet/pythonnet/issues/743)
- A new issue related to having possibly fixed the previous issue, is that on a second run of a script, Unity will crash.
  - Seems to be related to using external libraries https://github.com/pythonnet/pythonnet/issues/701, https://github.com/pythonnet/pythonnet/pull/958
    - This seems to happen with numpy and scipy (which uses numpy), but not with sympy.