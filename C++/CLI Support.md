# Welcome

Welcome to the C++/CLI support page. I found that only a few has a clear idea of what to do to make SharpDevelop support C++ completely. Hence, I created this page to enable all to know what is actually needed.

Anyone can contribute to this page to make it the central point of discussion for C++/CLI support.

This page was created based on my discussions with Bernhard Spuida, David Srbecky and some other developers.

## Content

Chris recommends one to explore Visual C++ 2008 before starting to work on the C++ editor.
A free trial copy can be downloaded [here](http://www.microsoft.com/express/download/#webInstall).

Anyone interested in implementing the C++/CLI support must first explore the partial add-in project available in the samples/ directory in the SharpDevelop source code. It may be obtained [here](http://sharpdevelop.net/OpenSource/SD/Download/GetFile.aspx?What=Source&Release=Montferrer). The sample has a basic C++ project. It just needs some modifications.

The following improvements are needed to make it workable:

* Make MSBuild to communicate with the compiler and execute the output.
* Allow creation of C++ project files.
* Allow creation of new files to the C++ project.
* Create a 'project options' dialog.
* Create code-completion service for C++ projects.
* Create the Smart-Indentation service.


They are further briefly explained below:

:::_I will edit these soon... Forgive me, but without any help these can be tough.{BR}
I will surely edit this within a day or two._


### 1. Combining the C++ compiler and the MSBuild

If MSBuilt is integrated with C++, it would be pretty easy for extending C++ support.

Looking at the CodeGuru website [article](http://www.developer.com/net/cplus/article.php/3807746) on MSBuild tasks, gives us a rough idea on what MSBuild is what it does in the VC++. 

A short gist of the article would be this:

_MSBuild is a documented, powerful, and extensible build engine that far exceeds the capabilities of the previous Visual C++ build engine. MSBuild takes Items and associated Properties as inputs into a Task, and Tasks are grouped together into Targets to form a high-level build activity. MSBuild will be welcomed by C++ developers who miss the power and expressiveness of MAK files, and for developers who have yet to explore the world of build customization and extension, the introduction of MSBuild as the project file format for Visual C++ 2010 represents the best time to get started._

:::::::::::::::::::::::::::::::::::::::::::::- _CodeGuru_

**But, this step is very difficult to accomplish by ourselves and it is not worth the effort as Microsoft will do just that in its upcoming VC++ of the VS 2010 edition. Hence, we will not work on it now.**

Instead, we will 'call' MSBuild after the compiler finishes its work. We will use the sample project code given in the /samples directory.

_You have to build the #D first before building any of the sample projects or add-ins._

Explore a little of the code with some IDE(either use #D itself or use VS08 if you have it). Find out where the compiler is called. There you may have to make some changes to make it call or trigger the MSBuild instead.

### 2. Creating project files
{BR}{BR}
### 3. Creating new files in the project
{BR}{BR}
### 4. Create a 'project options' dialog
{BR}{BR}
### 5. Code-completion service

You can use the sample project 'HTMLSyntaxcolorizer' as an example for this. That should effectively prove to be a first step.

### 6. Smart Indentation service
{BR}{BR}



## References
* [C++ Settings/Specifications](http://msdn.microsoft.com/en-us/library/w7hc4wz6.aspx){BR}
* [Visual C++ Whats New?](http://msdn.microsoft.com/en-us/library/zdbe067e.aspx){BR}
* [MSBuild for Visual C++ 2010](http://www.codeguru.com/columns/kate/article.php/c15857/){BR}
* [Custom MSBuild tasks for Visual C++](http://www.developer.com/net/cplus/article.php/3807746){BR}



## Contributers and Interested Members
* [VijayWroX](http://www.community.sharpdevelop.net/members/VijayWroX.aspx)
