* [WPF Persistence Specification](http://www.microsoft.com/downloads/details.aspx?FamilyId=3356AF19-A36E-4D6D-9D13-C37DB81EE607&displaylang=en)
* The WpfDesign library is meant to contain only the basic designer extensibility framework and interfaces for use by designer extensions.
* All public types and methods in the WpfDesign library should be documented with xml comments. 
* WpfDesign.Designer contains the designer implementation: the main DesignSurface, the service implementations, and designer extensions for the built-in WPF controls
* WpfDesign.XamlDom is a document object model that contains a XmlDocument and the object instances created from it. XamlDom contains a custom XAML parser.
* WpfDesign doesn't use XAML directly: The abstract DesignItem class in WpfDesign allows plugging in a custom backend.

### Tasks
[WPF Designer Tasks](http://laputa.sharpdevelop.net/HelpWantedWPFDesignerTasks.aspx) (rather old post from Daniel)
