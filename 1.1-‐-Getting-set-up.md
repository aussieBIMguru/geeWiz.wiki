My recommended setup process to use the geeWiz resources is as follows...

# Visual Studio
If you do not have a C# capable IDE (_integrated developer environment_) installed, you will need one first! Whilst some people prefer other IDE's such as those by JetBrains, my preference and recommendation is [Visual Studio](https://code.visualstudio.com/). If you are producing commercially viable software, it is recommended to use the paid version, however if you are using it recreationally you can use the (free) community version.

The installation steps for Visual Studio are self explanatory, however it is recommended that you ensure you have administrative privileges on your machine to make the process more straightforward. As well as this, I recommend using no earlier than **version 17.10.1**. This will enable some features of the next resource I recommend installing.

![The geeWiz toolbar, opened in Visual Studio.](https://github.com/aussieBIMguru/geeWiz/blob/main/Wiki/Images/geeWiz_VisualStudio.jpg)

**Above:** A typical view of geeWiz in Visual Studio.

# NicePoint Revit template(s)
geeWiz is developed on the back of a fantastic set of templates for beginners to C# and Revit add-in development, [Nic3Point](https://github.com/Nice3point/RevitTemplates) by [Roman Golev](https://www.linkedin.com/in/romangolev/). These provide a lot of convenient features, including but not limited to:
* An easy template to begin from, with many common files and resources set up
* Support from Revit 2020-2025, with automatic package/library targeting
* Configurations to suit debug and release building, including embedding of resources

geeWiz customizes this template much further than where the Nic3Point template begins from, and we also install the '_AdWindows_' package by Nic3Point as well to support some form features (does not ship with the template by default - use Nuget to install if needed).

Instructions to install the Nic3Point Revit templates to Visual Studio and your computer can be found [here](https://github.com/Nice3point/RevitTemplates/wiki).

![The Nic3Point Revit templates.](https://github.com/aussieBIMguru/geeWiz/blob/main/Wiki/Images/geeWiz_Nic3Point.jpg)

**Above:** The Nic3Point Revit templates on Roman's github.

# GitHub Desktop
I highly recommend setting up a GitHub account and installing [GitHub desktop](https://desktop.github.com/download/). You are welcome from there to fork/clone the geeWiz repository from my page to view, edit and build upon it as you wish. Please read my license terms to ensure you provide appropriate credit where due. If you are comfortable with doing so, you can also work with GitHub directly in Visual Studio - generally best practice when working with other team members.

For solo development, I generally set up my workflow as follows:
* I keep the source code for my add-in on my local computer
* When I am finished testing and reviewing my code, I replace my local GitHub desktop contents
* I push the files to origin, allowing me to return to this point if needed

Whilst this is a bit 'dumb' in practice compared to industry practice, I like that this approach means that if I need it, my GitHub desktop copy is always one version back in case I mess something up (it happens!).

# Coding with a Co-pilot
There are a variety of AI Co-pilot's you might consider introducing into your development process. Personally, I tend to work with ChatGPT to the side, as I've found 'in session' Co-pilot's can become a bit too persistent/intrusive to my flow - I'm still not used to this, but will likely get there eventually.

Some options if you are interested in this include:
* [GitHub co-pilot](https://github.com/features/copilot)
* [Visual Studio Code](https://code.visualstudio.com/)
* [Claude](https://claude.ai/)
* [ChatGPT](https://chatgpt.com/)

# Ready to roll?
That's about it in terms of getting set up! There's obviously many more tools you can add to your overall process, but hopefully the above tips help you get started using geeWiz, or your own add-ins that borrow and build upon what it offers. Enjoy!