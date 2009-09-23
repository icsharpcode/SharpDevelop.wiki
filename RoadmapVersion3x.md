The SharpDevelop "Montferrer" (3.0) version is based on Microsoft .NET Framework 3.5. Development started on 22nd December 2006.

# What's already in there
Integration builds are available on our [build server](http://build.sharpdevelop.net/BuildArtefacts/). These represent work in progress and might break.

# Goals
Areas we expect problems

* [[WPF Designer|WPFDesignerImplementationNotes]] (removed from 3.0, now planned for 4.0)

Areas we need to rewrite SharpDevelop:

* View Content interfaces - see [IViewContent refactoring explained](http://laputa.sharpdevelop.net/IViewContentRefactoringExplainedSD21234.aspx)

Areas for improvement:

* [[Debugger|DebuggerPlans]]
* Add formatting options for NRefactory-generated code.
* REMOVED Database Tools (see [Dickon's blog](http://community.sharpdevelop.net/blogs/dickonfield/default.aspx) - help welcome)
    * What about using the Databaseengine "MyMeta.dll" of [MyGeneration](http://sourceforge.net/projects/mygeneration)? It 
*** is open Source, 
*** has a database-ddl-dom, 
*** has drivers vor many different database-systems/uml/xml (oledb, oracle, sqllite, uml, ...
*** can persist its ddl-dom to/from xml
* Context-dependant code completion: determine the type an expression in a certain context needs to have. Can be used to improve code-completion in many cases; is required for code-completion on implicitly typed lambda expressions

New features:

* REMOVED Windows Workflow Foundation  (WF) designer integration
* Windows Presentation Foundation / XAML support
* Class Designer (please see [Itai's blog](http://community.sharpdevelop.net/blogs/itaibh/default.aspx) - he is also looking for help)
* [PowerShell](http://blogs.msdn.com/powershell/) (PS) templates / maybe PS integration
* C# 3.0 ([LINQ](http://msdn2.microsoft.com/en-us/netframework/aa904594.aspx)) code completion support
* [[Refactoring Support|RefactoringPlans]] (most important: "Extract Method", "Introduce Variable", "Move class to namespace" and "Change method signature"), infrastructure for adding more refactorings as SharpDevelop AddIns

Feature changes:

* NAnt support will be removed (happened in rev 2192:2193)
* NDoc support will be removed, to be replaced with support for [Sandcastle](http://blogs.msdn.com/sandcastle/) (happened in rev 2658, [SHFB](http://codeplex.com/SHFB/))
* NCover (code coverage) will be replaced (happened in rev 2744, replaced with [PartCover](http://sourceforge.net/projects/partcover))

Nice to have ("wish list" - not assigned, but would be great if contributed):

* Profiling support (Siegfried is working on this for SharpDevelop 3.1)
* Unit Tests: "Create unit tests" feature
* "GAT-like" templating system [see GAT](http://msdn2.microsoft.com/en-us/teamsystem/aa718948.aspx)




# Non-Goals
* UI rewrite for SharpDevelop to move from Windows Forms to WPF. This is planned for later releases. However, prototyping such a WPF "frame" is very welcome in the Montferrer time frame.

# Release Plans
* Beta 1: 2/19/2008
* Beta 2: 8/22/2008
* Beta 3: 12/15/2008
* Release candidate: 01/22/2009
* 3.0.0: 02/10/2009
* 3.1.0: 09/21/2009
