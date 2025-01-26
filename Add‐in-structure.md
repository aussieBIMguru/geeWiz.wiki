geeWiz is structured based on my developing preferences - it will not necessarily reflect industry or best practices, and some aspects of add-in development for Revit don't really have one anyway, the fun part about C# development is it's _up to you_ how you want to work! Having said that, I will break down the logic of how I structure the add-in in source code below.

# Root structure

![The geeWiz toolbar structure.](https://github.com/aussieBIMguru/geeWiz/blob/main/Wiki/Images/geeWiz_Structure1.jpg)

**Above:** The breakdown of geeWiz at the root level.

At the rool level, we have:
* Dependencies : packages and assemblies the add-in depends on
* Various folders we will discuss later
* The geeWiz.sln (solution) file : Double click this to access the project
* The geeWiz.addin (add-in) file : Sets up the assembly/dll file
* The Application.cs Class : Responsible for launching the add-in in Revit

For the most part, you generally don't need to understand too much at this level if you're new to C#/Visual Studio. Important things to note include that the add-in's unique Id and name/assembly (dll) name are stored in the _geeWiz.addin_ file. You should always ensure you are using a unique Guid for your add-in, which you can do using the '_Create GUID_' tool in Visual Studio in the '_Tools_' menu.

Now that we have covered the root level files, we will elaborate on the contents of each folder - generally these are unique to my setup from here.


# Commands folder

This is where I keep all classes that are ran by buttons on the related Ribbon Tab in Revit. We bind these commands on Revit startup using the '_Application.cs_' class, and they will remain bound until that Revit session is finished.

Generally, my preferred structure for a commands library is as follows:

`📂 Commands`

 `↳ 📂 _Panel name_`

    `↳  #️⃣ Cmd__PushButton name_`

    `↳  #️⃣ Cmd__PulldownButton name_`

        `↳ #️⃣ Cmd_CommandClass.cs`

        `↳ #️⃣ Cmd_CommandClass.cs`
