The SharpDevelop "Montferrer" (3.0) version is based on Microsoft .NET Framework 3.0 (WPF, WCF, WF and CardSpace technologies). Development started on 22nd December 2006.

# What's already in there
The Alpha versions on the [build server](http://build.sharpdevelop.net/BuildArtefacts/) already contain (incomplete) C# 3.0 code completion support, a class diagram AddIn and the beginning of what will become the WPF Designer.
Do not expect these preview builds to be stable - we might temporarily remove features when we work on central parts, e.g. the work for SD2-1234 will require removing the forms designer for a short amount of time.

# Goals
Areas we expect problems

* WPF Designer

Areas we need to rewrite SharpDevelop:

* View Content interfaces - see [IViewContent refactoring explained](http://laputa.sharpdevelop.net/IViewContentRefactoringExplainedSD21234.aspx)

Areas for improvement:

* [[Debugger|DebuggerPlans]]
* Add formatting options for NRefactory-generated code.
* Database Tools (see [Dickon's blog](http://community.sharpdevelop.net/blogs/dickonfield/default.aspx) - help welcome)
    * What about using the Databaseengine "MyMeta.dll" of [MyGeneration](http://sourceforge.net/projects/mygeneration)? It 
*** is open Source, 
*** has a database-ddl-dom, 
*** has drivers vor many different database-systems/uml/xml (oledb, oracle, sqllite, uml, ...
*** can persist its ddl-dom to/from xml
* Context-dependant code completion: determine the type an expression in a certain context needs to have. Can be used to improve code-completion in many cases; is required for code-completion on implicitly typed lambda expressions

New features:

* Windows Workflow Foundation  (WF) designer integration
* Windows Presentation Foundation / XAML support
* Class Designer (please see [Itai's blog](http://community.sharpdevelop.net/blogs/itaibh/default.aspx) - he is also looking for help)
* [PowerShell](http://blogs.msdn.com/powershell/) (PS) templates / maybe PS integration
* C# 3.0 ([LINQ](http://msdn2.microsoft.com/en-us/netframework/aa904594.aspx)) code completion support
* [[Refactoring Support|RefactoringPlans]] (most important: "Extract Method", "Introduce Variable", "Move class to namespace" and "Change method signature"), infrastructure for adding more refactorings as SharpDevelop AddIns

Feature changes:

* NAnt support will be removed (happend in rev 2192:2193)
* NDoc support will be removed, to be replaced with support for [Sandcastle](http://blogs.msdn.com/sandcastle/) (happened in rev 2658, [SHFB](http://codeplex.com/SHFB/))
* NCover (code coverage) will be replaced (happened in rev 2744, replaced with [PartCover](http://sourceforge.net/projects/partcover))

Nice to have ("wish list" - not assigned, but would be great if contributed):

* Profiling support
* Unit Tests: "Create unit tests" feature
* "GAT-like" templating system [see GAT](http://msdn2.microsoft.com/en-us/teamsystem/aa718948.aspx)



# Non-Goals
* UI rewrite for SharpDevelop to move from Windows Forms to WPF. This is planned for later releases. However, prototyping such a WPF "frame" is very welcome in the Montferrer time frame.

# Release Plans
* no dates
