## Installing Python for Unity
[Python for Unity](https://docs.unity3d.com/Packages/com.unity.scripting.python@4.0/manual/index.html) is an experimental package that allows a user to run python scripts in Unity. Since it is experimental, there is an unconventional way of installing it:<br>
### For 2021 Unity versions
In Window > Package Manager ><br>
![](https://github.com/SimplyJacoby/Unipy/blob/main/Images/AddPackageByName.png)<br>
Enter `com.unity.scripting.python`. No need to enter a version, it should install the most recent.<br>
### For older Unity versions
In Window > Package Manager ><br>
![](https://github.com/SimplyJacoby/Unipy/blob/main/Images/AddPackageByGitURL.png)<br>
Enter `https://github.com/needle-mirror/com.unity.scripting.python.git`.<br>
This method is a little less desirable because you are sourcing Python for Unity from a third party git repository. I would assume updates to this repo will not be immediate.

## Getting Started
[Python for Unity Settings Documentation](https://docs.unity3d.com/Packages/com.unity.scripting.python@4.0/manual/settings.html)<br>
### Points of Note
* Version 4.0.0exp5 uses Python 3.7.9
* You can add any Python library you need to this Python installation
  * Go to Edit > Project Settings > Python for Unity > Spawn Shell in environment
  * Use pip to install any library you need
* Compatible with requirements.txt file to ensure everyone is using the same libraries and versions

## Guide
[Python for Unity Guide](https://docs.unity3d.com/Packages/com.unity.scripting.python@4.0/manual/inProcessAPI.html)
In this repository I have created a simple Unity project that can run a Python script. You can look through that to get a feel for what you can do.
### Calling the Python Script in a C# Script
* Include these imports<br>
`using UnityEditor.Scripting.Python;`<br>
`using UnityEditor;`<br>
`using UnityEngine;`
* To run a Python file:
  * `PythonRunner.RunFile($"{Application.dataPath}/name_of_python_file.py");`
* You don't have to use `Application.dataPath`, the Python file can be stored anywhere.
### Using a Python script to collect and send data
* You can access UnityEngine in Python, simply `import UnityEngine` and use it how you would in C#
  * For example if you wanted to get the text of a UI Text object, you would write something like this:
    * `UnityEngine.GameObject.Find("name_of_ui_text_object").GetComponent("UnityEngine.UI.Text").text`
  * To set the text you would write this:
    * `UnityEngine.GameObject.Find("name_of_ui_text_object").GetComponent("UnityEngine.UI.Text").text = "new text"`
* You can access variables from the calling C# script as long as they are global and public.
  * To get the value of a variable you would write:
    * `UnityEngine.GameObject.Find("name_of_object_that_holds_script").GetComponent("name_of_c#_class").variable_name`
  * To set the value of a variable you would write:
    * `UnityEngine.GameObject.Find("name_of_object_that_holds_script").GetComponent("name_of_c#_class").variable_name = 6`
  * This seems to work with any kind of primitive type and their wrappers, as well as arrays.
### Points of Note
* There is not a way to simply pass Unity or C# data directly to a Python function. Data must be gathered by Python so I recommend creating an intermediary Python script to act as a messenger between the Python function you wish to interact with and the Unity/C# code.
* You can access UnityEngine in Python, simply `import UnityEngine` and use it how you would in C#
  * For example if you wanted to get the text of a UI Text object, you would write something like this:
    * `UnityEngine.GameObject.Find("name_of_ui_text_object").GetComponent("UnityEngine.UI.Text").text`
* You can access variables from the calling C# script as long as they are global and public.
  * `UnityEngine.GameObject.Find("name_of_object_that_holds_script").GetComponent("name_of_c#_class").variable_name`
  * This seems to work with any kind of primitive type and their wrappers, as well as arrays.