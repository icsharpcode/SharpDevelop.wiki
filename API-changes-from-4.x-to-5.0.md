# API changes from 4.x to 5.0

For a description of the major architecture changes, see **blog post**.

This wiki page contains a list with some commonly-used types, and where they were moved in SharpDevelop 5.
This table is highly incomplete. If you are having trouble with the new API in SD 5.0, feel free to ask questions in the [forum](http://community.sharpdevelop.net/forums/11.aspx).

| 4.x        | 5.0  |
|:-------------:|-------------|
| IClass | ITypeDefinition  (in ICSharpCode.NRefactory.TypeSystem) |
| ICommand | System.Windows.Input.ICommand |
| ICompilationUnit | IUnresolvedFile (in ICSharpCode.NRefactory.TypeSystem) |
| IDocument | moved to ICSharpCode.NRefactory.Editor  |
| IReturnType | ITypeReference (unresolved) or IType (resolved) |
| ITextBuffer | ITextSource (in ICSharpCode.NRefactory.Editor) |
| Location | ICSharpCode.NRefactory.TextLocation |
| TextLocation | moved to ICSharpCode.NRefactory |

Incomplete list of changed paths in AddInTree:

| 4.x        | 5.0  |
|-------------|-------------|
| `/Workspace/Tools` | `/SharpDevelop/Workbench/Tools` |
| `/Workspace/Parser` | `/SharpDevelop/Parser` |
