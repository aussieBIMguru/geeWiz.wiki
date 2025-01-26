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

_See: Commands_

This is where I keep all classes that are ran by buttons on the related Ribbon Tab in Revit. We bind these commands on Revit startup using the '_Application.cs_' class, and they will remain bound until that Revit session is finished.

Generally, my preferred structure for a commands library is as follows:

📂 Commands
>📂 Panel name
>>#️⃣ Cmd_PulldownButton name
>>>#️⃣ Cmd_CommandClass1.cs\
>>>#️⃣ Cmd_CommandClass2.cs\
>>>#️⃣ etc.

It's completely up to you how you structure your folders - as long as you use consistent Name spaces they will have no impact on how your code is held together as an add-in/application. My recommendation is to structure your folders and classes in a way that emulates your add-in structure when it is viewed in Revit.


# Extensions folder

_See: Extension classes_

This folder contains Extension classes, which add additional methods to pre-existing classes in the Revit API. This allows for code that is easier to write and read, and ensures you only use particular methods for particular class instances. This is an optional way to code, and differs from declaring functions that only take arguments.

I typically name Extension classes with the syntax _'Class name_Ext.cs'_. I prefix all extension methods with _'Ext_'_.

![An example of a geeWiz extension method.](https://github.com/aussieBIMguru/geeWiz/blob/main/Wiki/Images/geeWiz_Structure2.jpg)

**Above:** An example of a method which extends the Document class to run a safe deletion.


# Forms folder

_See: Forms_

This folder contains Form related files, which support all of the user interfaces contained in geeWiz. I use a combination of Winforms and Wpf as I am still getting the hang of the latter at this point in time. The structure is shown and summarized below.

![The geeWiz forms folder.](https://github.com/aussieBIMguru/geeWiz/blob/main/Wiki/Images/geeWiz_Structure3.jpg)

**Above:** The geeWiz Forms folder structure.

Folders and files are as per below:
* Bases: The raw form classes, generally not used directly
* Winforms: Classes specific to WinForm based forms
* Wpf: Xaml/Class files specific to Wpf based forms
* Custom.cs: The base forms which are called upon in user interfaces
* FormResult: The class to which I store form related results

Note that there are additional task specific user interfaces in the add-in, which are generally stored under the Document extension methods.


# General folder

_See: General classes_

This folder contains classes which do not belong to commands, extensions or utilities specifically. These are commonly acting as 'helper classes' which support the functionality of core tools which geeWiz contains.

![The geeWiz general folder.](https://github.com/aussieBIMguru/geeWiz/blob/main/Wiki/Images/geeWiz_Structure4.jpg)

**Above:** The geeWiz General folder structure.

Files are as per below:
* Availability.cs: Classes to handle command availability, generally associated at startup
* ColouredTabs.cs: A class that handles the colouring of Revit view tabs
* ErrorSwallower.cs: A class that can suppress warnings during a transaction
* Globals.cs: A class which holds constant values that the add-in can reference anywhere
* Warden.cs: A class that intercepts and addresses problematic Revit commands