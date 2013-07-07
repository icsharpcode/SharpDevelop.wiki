AvalonEdit is the name of the new WPF-based text editor in SharpDevelop 4.x "Mirador"

# Download

**Source code**: You can download AvalonEdit as part of SharpDevelop 4.x from our [[git repository|Accessing the Repository]] or from the [build server](http://build.sharpdevelop.net/BuildArtefacts/). These builds target .NET 4.0, but the AvalonEdit source code can can still be compiled for .NET 3.5 SP1 (change the target framework and remove the DOTNET4 conditional compilation symbol).
You will need to run 'debugbuild.bat' for compiling SharpDevelop so that GlobalAssemblyInfo.cs gets generated.

**Binaries**:
* [NuGet package](http://nuget.org/packages/AvalonEdit)
* [Download on CodeProject](http://www.codeproject.com/KB/edit/AvalonEdit.aspx)

# Documentation
The source code download of AvalonEdit contains sources for a help file (created with Sandcastle, if you don't like reading the XML sources).
The compiled help file is available as download on the [CodeProject article](http://www.codeproject.com/KB/edit/AvalonEdit.aspx).

# Blogs Posts / Articles on AvalonEdit

## From the Team

* [Using AvalonEdit - CodeProject article](http://www.codeproject.com/KB/edit/AvalonEdit.aspx)
* 'lost chapters' from above article: removed because the article got too long; not completely finished
    * [Document](http://danielgrunwald.de/coding/AvalonEdit/document.php)
    * [Rendering](http://danielgrunwald.de/coding/AvalonEdit/rendering.php)
* [Forum post on retrieving syntax highlighting information](http://community.sharpdevelop.net/forums/p/10458/28830.aspx#28830)
* [Forum post on converting syntax-highlighted text to HTML](http://community.sharpdevelop.net/forums/p/10768/29657.aspx#29657)
* [Forum post on converting from the old .xshd format](http://community.sharpdevelop.net/forums/p/10468/28886.aspx#28886)
* [Forum post on tooltips](http://community.sharpdevelop.net/forums/p/9113/30922.aspx#30922)
* [WPF Text Rendering Performance](http://community.sharpdevelop.net/blogs/dsrbecky/archive/2011/09/04/WPF-text-rendering-performance.aspx)
* [Forum post on custom highlighting (ANSI escape sequences)](http://community.sharpdevelop.net/forums/t/13903.aspx)
* [Forum post on using AvalonEdit as a rich text editor](http://community.sharpdevelop.net/forums/t/16172.aspx)

## On the Web

* [AS3 Syntax Highlighting](http://sindney.com/blog/posts/as3-syntax-in-avalonedit/)
* [SQL Syntax Highlighting](http://stackoverflow.com/questions/4255398/wpf-avalonedit-sql-xhsd-request)
* [Load custom syntax highlighting from embedded resource](http://stackoverflow.com/questions/5057210/how-do-i-create-an-avalonedit-syntax-file-xshd-and-embed-it-into-my-assembly)
* [Rendering text as upper-case without changing the TextDocument](http://stackoverflow.com/questions/11487234/uppercasing-in-avalonedit)


# VS10

* [Future Focus](http://blogs.msdn.com/charlie/archive/tags/Future+Focus/default.aspx) blog posts

# Links to WPF Topics

* [WPF Text Blog](http://blogs.msdn.com/text/) (quite a few interesting blog posts)
* [A fast font drop down list](http://www.bennedik.de/2007/10/wpf-fast-font-drop-down-list.html)
* [Advanced Text Formatting](http://msdn.microsoft.com/en-us/library/ms754036.aspx)

# Links to Algorithms

* [Interval Tree](http://en.wikipedia.org/wiki/Interval_tree#Augmented_tree)
* [Ropes: an Alternative to Strings](http://www.cs.ubc.ca/local/reading/proceedings/spe91-95/spe/vol25/issue12/spe986.pdf)
* [AVL Tree](http://en.wikipedia.org/wiki/Avl_tree)
* [Red-Black Tree](http://en.wikipedia.org/wiki/Red_black_tree)
