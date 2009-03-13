# Google Summer of Code
Google Summer of Code is a program that offers student developers stipends to write code for various open source projects.  It has taken place for the last three years and the last year 130 organizations and 900 students took part in the program.  In order to participate in the program, you must be a student.  The stipend is worth 5000 USD per accepted student developer - 4500 USD goes to the student and 500 USD goes to the mentoring organization.

For more information about the program see [http://code.google.com/soc/](http://code.google.com/soc/)

# SharpDevelop
SharpDevelop is a open source IDE for C#, VB.NET and other languages on the .NET platform - Boo and F# are supported ‘out of the box', AddIns for other languages like IronPython are available separately.  It is an alternative to Microsoft's Visual Studio .NET.  It includes features like forms designer, code completion, code generation, integrated debugger, refactoring support, SVN integration, code conversion between C# and VB.NET, integrated support for testing and many others.  SharpDevelop is translated by the community to over 18 languages and it is downloaded over 1000 times each day.

For more information see [http://www.icsharpcode.net/OpenSource/SD/](http://www.icsharpcode.net/OpenSource/SD/)

# Timeline
March 18 ~12 noon PDT / 19:00 UTC: List of accepted mentoring organizations published on the Google Summer of Code 2009 site. {BR}
March 23 ~12 noon PDT / 19:00 UTC: Student application period opens. {BR}
April 3 5:00 PM PDT / ~12 noon PDT / 19:00 UTC: Student application deadline. {BR}

For the whole timeline see [http://socghop.appspot.com/document/show/program/google/gsoc2009/faqs#timeline](http://socghop.appspot.com/document/show/program/google/gsoc2009/faqs#timeline)

# Mentors
<table>
<td><a href="DavidSrbecky">David Srbecky</a></td>
<td>Email: dsrbecky(at)gmail.com</td>
<tr>
<td> </td>
<td>MSN: dsrbecky(at)gmail.com</td>
</tr><tr>
<td> </td>
<td>Skype: dsrbecky</td>
</tr><tr>
<td> </td>
<td>ICQ: 153888796</td>
</tr><tr>
<td><a href="DanielGrunwald">Daniel Grunwald</a></td>
<td>Email: daniel(at)danielgrunwald.de</td>
</tr><tr>
<td><a href="MattWard">Matt Ward</a></td>
<td>Email: mrward(at)users.sourceforge.net</td>
</tr><tr>
<td><a href="http://www.icsharpcode.net/pub/relations/spuida.aspx">Bernhard Spuida</a> </td>
<td>Email: bernhard.spuida(at)gmail.com</td>
</tr>
</table>

If you have any questions, please feel free to contact us. {BR}
You can also reach us thought the public forum: [http://community.sharpdevelop.net/forums/](http://community.sharpdevelop.net/forums/)

# How to apply
You need to submit your application before the 31th March. {BR}
The application is submitted via Google.  Do not send the applications directly to us. {BR}
If you want to discuss your idea with us, please feel free to contact us.
(preferably sooner rather then later)

See this page for some advice: [http://code.google.com/p/google-summer-of-code/wiki/AdviceforStudents](http://code.google.com/p/google-summer-of-code/wiki/AdviceforStudents)


# Project Ideas
<table border="1">
</tr><tr>
<td>**Project ideas are currently being added or expanded, come back regularly if you don't see something you like.**</td>
</tr>
</table>

Note that you will be expected to complete most of the projects in C#.

Note that this list is by no means exhaustive or fixed.  Feel free to modify the ideas to your liking or even better - come up with your own idea.

You can also look for additional ideas on the following two pages: {BR}
* [[User Wish List|Wish List]]
* [[Features you could help us with]]
(You might need to expand or trim down an idea to make it suitable as a project)

{BR}
{BR}
#### ** ASP.NET (.aspx) support **
Difficulty: Varies

The whole ASP.NET support is a huge task and you are expected to focus only on some specific
area which you like.

See the dedicated page for [[Support for asp.net|ASP.NET Support]]

#### ** XAML code-completion **
Difficulty: Medium

Extend the XAML code completion to include support for attached properties, events, and markup extensions.
Some specific markup extensions like 'Binding' can also have code-completion for some of their properties (e.g. 'ElementName').

Also, it might be a good idea to look at the new features in XAML 2009, the new version of XAML shipping with Visual Studio 2010.


{BR}
#### ** Edit and Continue for C# **
Difficulty: Hard {BR}
Required skills: Compiler design, IL bytecode {BR}
Mentor: David Srbecky

You do not have to worry about the debugger/runtime side of this.  What we need is C# compiler that is able to generate updated IL code, metadata and symbols.  Modifying the mono compiler is probably the best way to go.

{BR}
#### ** Edit and Continue for any language **
Difficulty: Medium  to hard{BR}
Required skills: IL bytecode {BR}
Mentor: David Srbecky

This is other approach to Edit and Continue.  It is more general, but also slower.  Instead for modifying the compiler, just recompile the whole program and then find differences between the old and new assembly.

Mono.Cecil is probably best for reading the assemblies.

{BR}
#### ** VB 9.0 (LINQ) code-completion support **
Difficulty: Varies {BR}
This involves adding support for the new VB 9.0 features to SharpDevelop's code-completion engine. This is shared between C# and VB, so some features for LINQ support are already present and just need some adjustment because VB has different LINQ features.

{BR}
#### ** VB 9.0 parser (XML literals) **
The VB parser in NRefactory needs to be improved for VB 9.0. The main task would be to add support for XML literals. This requires adding the node types to the abstract source tree; and implementing a lexer and parser for VB's XML literals. The existing VB lexer needs to enter some kind of special mode when it detects an XML literal, as VB uses different lexical rules in XML literals. See the VB specification for details.
Knowledge of LL-parsers is required.

{BR}
#### ** Pretty Printer **
Difficulty: Easy

Finish the output for C# and VB in NRefactory (see NRefactory in src\Libraries\NRefactory)

{BR}
#### ** Refactoring **
Difficulty: Varies

Implement some refactorings like "Extract Method" etc.
(requires the pretty printer)

Several students can potentially work on several different refactorings.

{BR}
#### ** Profiling support **
Difficulty: Hard {BR}
Required skills: COM Interop, Unmanaged code {BR}
Mentor: David Srbecky

This project might involve some coding in C.  The goal of this project is to create .NET profiler and 
to fully integrate it with SharpDevelop.  There might already be some open-source profilers out there
which could be used as a starting point.  However, note that to be compatible with SharpDevelop the 
code would have to be licence under LGPL or compatible license.

{BR}
#### ** Guidance automation equivalent **
See http://guidanceautomation.net

{BR}
#### ** Integration of C++/CLI **
Difficulty: Varies

Difficulty varies depending on the level of support of the language.
There is already a sample C++ AddIn in the SharpDevelop 'samples' directory, it only needs some simple improvements to get usable: allow creating new C++ projects, allow adding new files to C++ projects, create 'Project Options' dialog. This part would be easy.
On top of that, it would be nice to have C++ code-completion - here you would have to look for available open source C++ parsers/code-completion engines and try to integrate one into SharpDevelop.

{BR}
#### ** Support for your favourite .NET language **
Difficulty: Varies

Difficulty varies depending on the level of support of the language
(both parser and code-completion support would be preferred).

You can basically implement back-end for any .NET you like.  
Bonus points if the language is widely used.

{BR}
#### ** VIM plugin or integration **
Difficulty: Hard {BR}
Required skills: VIM source code, C, Managed-Unmanged interop

Make it possible to edit the source code using all the VIM commands.  It is not feasible just to 
reimplement VIM in C# so the best way to go is probably to use take real VIM and make it play nice
with SharpDevelop.  VIM has a usable COM interface, but it might not have all the necessary features
so some tweaks to the VIM source code might be necessary.
A "cheap" thing to do would be to just implement VIM shortcuts to replace the #Develop keyboard shortcuts.

{BR}
#### ** Emacs plugin or integration **
Difficulty: Hard {BR}

VIM has been mentioned, so to avoid religious wars, Emacs needs to be mentioned as well.
For implementing Emacs, the same considerations as for VIM hold true.

{BR}
#### ** Integrated Bug Tracking **
Difficulty: varies {BR}

Easy, fast, ready-to-go bug/feature tracking for a single developer {BR}
Option to integrate with team-based bug tracker backends {BR}
Integration with SCM system (subversion etc.) to link bugs to SCM revisions

{BR}
#### ** Customization of all keyboard shortcuts **
Difficulty: Medium to hard {BR}

Probably involves abstracting all actions to some kind of global list and providing a central accesspoint in the addin model where addins can retrieve and store shortcuts. Currently, each addin handles its own shortcuts, so this would probably entail some re-engineering of the addin model and implementation. A particular challenge will be avoiding conflicts between addins that use this mechanism and those that rely on the current model, as there are third party addins which may not be adapted to a new model.

{BR}
#### ** Typed data set designer **
Difficulty: ? {BR}

This is more or less self-explanatory.
