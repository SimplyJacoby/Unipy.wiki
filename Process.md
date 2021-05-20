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
[Python for Unity Guide](https://docs.unity3d.com/Packages/com.unity.scripting.python@4.0/manual/inProcessAPI.html)
### Points of Note
* Version 4.0.0exp5 uses Python 3.7.9
* You can add any Python library you need to this Python installation
  * Go to Edit > Project Settings > Python for Unity > Spawn Shell in environment
  * Use pip to install any library you need
* Compatible with requirements.txt file to ensure everyone is using the same libraries and versions