# Welcome

Welcome to the C++/CLI support page. I found that only a few has a clear idea of what to do to make SharpDevelop support C++ completely. Hence, I created this page to enable all to know what is actually needed.

Anyone can contribute to this page to make it the central point of discussion for C++/CLI support.

This page was created based on my discussions with Bernhard Spuida, David Srbecky and some other developers.

## Content

Chris recommends one to explore Visual C++ 2008 before starting to work on the C++ editor.
A free trial copy can be downloaded [here](http://www.microsoft.com/express/download/#webInstall).

Anyone interested in implementing the C++/CLI support must first explore the partial add-in project available in the samples/ directory in the SharpDevelop source code. It may be obtained [here](http://sharpdevelop.net/OpenSource/SD/Download/GetFile.aspx?What=Source&Release=Montferrer). The sample has a basic C++ project. It just needs some modifications.

The first thing to do is implement support for MSBuild using the sample project code given in the /samples directory.

### The Procedure

Looking at the CodeGuru website [article](http://www.developer.com/net/cplus/article.php/3807746) on MSBuild tasks, gives us a rough idea on what MSBuild is what it does in the VC++. 

A short explanation would be this:
_MSBuild is a documented, powerful, and extensible build engine that far exceeds the capabilities of the previous Visual C++ build engine. MSBuild takes Items and associated Properties as inputs into a Task, and Tasks are grouped together into Targets to form a high-level build activity. MSBuild will be welcomed by C++ developers who miss the power and expressiveness of MAK files, and for developers who have yet to explore the world of build customization and extension, the introduction of MSBuild as the project file format for Visual C++ 2010 represents the best time to get started._
:::::::::::::::- _CodeGuru_
{BR}

The following improvements are needed to make it workable:

* Make MSBuild to communicate with the compiler and execute the output.
* Allow creation of C++ project files.
* Allow creation of new files to the C++ project.
* Create a 'project options' dialog.
* Create code-completion service for C++ projects.


They are further briefly explained below:

:::_I will edit this soon..._


### 1. Creating project files
{BR}{BR}
### 2. Creating new files in the project
{BR}{BR}
### 3. Create a 'project options' dialog
{BR}{BR}
### 4. Code-completion service

You can use the sample project 'HTMLSyntaxcolorizer' as an example for this. That should effectively prove to be a first step.









## References
* [C++ Settings/Specifications](http://msdn.microsoft.com/en-us/library/w7hc4wz6.aspx){BR}
* [Visual C++ Whats New?](http://msdn.microsoft.com/en-us/library/zdbe067e.aspx){BR}
* [MSBuild for Visual C++ 2010](http://www.codeguru.com/columns/kate/article.php/c15857/){BR}
* [Custom MSBuild tasks for Visual C++](http://www.developer.com/net/cplus/article.php/3807746){BR}



## Contributers and Interested Members
[VijayWroX](http://www.community.sharpdevelop.net/members/VijayWroX.aspx)
