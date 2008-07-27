The table lists the available third-party AddIns and the SharpDevelop versions they are available for. If you have written an AddIn for SharpDevelop, please add an entry to this page.

<table border="1">
<thead><tr>
<td>AddIn name</td>
<td>SD 2.0</td>
<td>SD 2.1/2.2</td>
<td>SD 3.0 alpha</td>
</tr></thead>
<tr>
<td><a href="http://sourceforge.net/projects/sdclassdiagram/">Class Diagram AddIn</a></td>
<td>No    </td>
<td>Yes    </td>
<td>Built-in</td>
</tr><tr>
<td><a href="http://sourceforge.net/projects/entitybuilder/  ">C# EntityClassBuilder</a>                                 </td>
<td>No    </td>
<td>Broken </td>
<td>No           </td>
</tr><tr>
<td><a href="http://sdwwf.sourceforge.net">Windows Workflow Foundation</a>                                               </td>
<td>No    </td>
<td>Broken </td>
<td>Built-in     </td>
</tr><tr>
<td><a href="http://www.codeplex.com/alex ">AStyle AddIn</a>                                                             </td>
<td>No    </td>
<td>Yes    </td>
<td>No           </td>
</tr><tr>
<td><a href="http://community.sharpdevelop.net/forums/thread/4085.aspx">ResourceToolkit AddIn</a>                        </td>
<td>Yes   </td>
<td>Built-in</td>
<td>Built-in     </td>
</tr><tr>
<td><a href="http://danielgrunwald.de/coding/coco/">Coco/R Custom Tool</a>                                               </td>
<td>No    </td>
<td>Yes     </td>
<td>No           </td>
</tr><tr>
<td><a href="http://www.tetzel.com/CocoR/">Coco/R language binding</a>                                                   </td>
<td>Yes   </td>
<td>No     </td>
<td>No           </td>
</tr><tr>
<td><a href="http://vbtricks.vb.funpic.de/index.php?id=587  ">To Do List Addin</a>                                       </td>
<td>Yes   </td>
<td>No     </td>
<td>No           </td>
</tr><tr>
<td><a href="http://sourceforge.net/projects/sd-addin-simian/">Simian addin - Identify duplication in source code</a>   </td>
<td>Yes   </td>
<td>No     </td>
<td>No           </td>
</tr><tr>
<td><a href="http://www.codeplex.com/Wiki/View.aspx?ProjectName=PythonBinding ">IronPython Backend-Binding</a>           </td>
<td>Yes   </td>
<td>No     </td>
<td>No           </td>
</tr><tr>
<td><a href="http://www.palmbytes.de/content/projects/sharpdevelop.htm ">Console addin</a>                               </td>
<td>Yes   </td>
<td>No     </td>
<td>No           </td>
</tr><tr>
<td><a href="http://nemerle.org/svn/corsavy-addin/trunk/  ">Nemerle Backend-Binding</a>                                  </td>
<td>Broken</td>
<td>No     </td>
<td>No           </td>
</tr><tr>
<td><a href="http://www.quickzip.org/products/components/new/install-builder-addin/">Install Builder - Create PocketPC-Cabinet</a></td>
<td>Yes   </td>
<td>Yes     </td>
<td>No         </td>
</tr><tr>
<td><a href="http://www.codeplex.com/sharpdevcommunity">Code Annotations</a>                                             </td>
<td>No    </td>
<td>Yes    </td>
<td>No</td>
</tr><tr>
<td><a href="http://hem.bredband.net/dotnet/selectword/">SharpSelectWord</a>                                             </td>
<td>No    </td>
<td>Yes    </td>
<td>Yes</td>
</tr><tr>
<td><a href="http://www.codeplex.com/sharpdevstylecop">StyleCop Integration - Source Code Analysis</a>                   </td>
<td>No    </td>
<td>No    </td>
<td>Yes</td>
</tr><tr>
<td><a href="http://community.sharpdevelop.net/blogs/christianhornung/archive/2008/07/27/reflector-addin-released.aspx">Reflector AddIn</a>                   </td>
<td>No    </td>
<td>Yes    </td>
<td>Built-in</td>
</tr>
</table>

Meaning of "No", "Yes", "Broken":

<table border="1">
<td>No</td>
<td>The AddIn is not available for this SharpDevelop version. It might be possible to port the AddIn to that SharpDevelop version. Ports from older to newer SharpDevelop versions should be easy, the other direction might be hard if the AddIn uses features not present in the previous SharpDevelop version. </td>
</tr><tr>
<td>Yes</td>
<td>The AddIn works with that SharpDevelop version.</td>
</tr><tr>
<td>Broken</td>
<td>The AddIn used to work with a previous build of that SharpDevelop version, but doesn't work anymore. Since the AddIns listed here are open-source, it is possible to fix the AddIn with a few minor changes (in some cases recompiling the AddIn is enough). We try to avoid breaking changes in released SharpDevelop versions, the AddIns that are listed as broken here were developed for early alpha/beta versions of the respective SharpDevelop version.</td>
</tr><tr>
<td>Built-in</td>
<td>We contacted the AddIn author and agreed to make the AddIn part of the official SharpDevelop releases. This has the advantage for the AddIn author that we'll fix the AddIn when doing breaking changes to SharpDevelop.</td>
</tr>
</table>
