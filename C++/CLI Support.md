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
{BR}{BR}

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



## Contributers and Interested Members
[VijayWroX](http://www.community.sharpdevelop.net/members/VijayWroX.aspx)
