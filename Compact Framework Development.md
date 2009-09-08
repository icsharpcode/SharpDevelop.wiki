The quick answer is "YES, you can develop Pocket PC applications with SharpDevelop".

Here is a list of things you will need:

SharpDevelop 3.xx (Surprise)

[.NET Framework 2.0 Software Development Kit (SDK) (IA64)](http://www.microsoft.com/downloads/details.aspx?familyid=F4DD601B-1B88-47A3-BDC1-79AFA79F6FB0&displaylang=en)

As of now, i'm not sure 3.5 is supported in SharpDevelop 3.xx{BR}
[Windows SDK for Windows Server 2008 and .NET Framework 3.5](http://www.microsoft.com/downloads/details.aspx?FamilyID=e6e1c3df-a74f-4207-8586-711ebe331cdc&displaylang=en)

4/2/09 - .Net CF 3.5 works in 3.0.0.3800.  You need to install [.Net CF 3.5](http://www.microsoft.com/downloads/details.aspx?FamilyID=e3821449-3c6b-42f1-9fd9-0041345b3385&displaylang=en) and [.Net CF 3.5 Power Toys](http://www.microsoft.com/downloads/details.aspx?FamilyID=c8174c14-a27d-4148-bf01-86c2e0953eab&displaylang=en).

4/2/09 - [OpenNETCF Smart Device Framework (SDF) (Community Version)](http://www.opennetcf.com/Products/SmartDeviceFramework/tabid/65/Default.aspx) works in version 3.0.0.3800.  This is a great tool for all Windows Mobile developers.  Everything they have implimented is available via winCE CoreDLL.DLL, but the SDF makes it a lot eaiser and its free.

4/2/09 - .Net CF 3.5 Class Library DLL successfully created and tested (version 3.0.0.3800).  Create a new VBNet Class Library (for Windows, not under Compact Framework), and change the Target Framework to Compact Framework 3.5 (click Project->Project Options->Compiling Tab, about half way down is a drop down box for Target Framework).

**Known errors :**{BR}
* [Windows Mobile Form Designer](http://community.sharpdevelop.net/forums/t/8893.aspx) (Can anyone comment on if this should still be here?)

* If you get an error such as: The "AddHighDPIResource" task failed unexpectedly. 
You miss a key in the registry: (add this and you'll manage to compile) {BR}
`[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\VisualStudio\9.0\Setup\VS]{BR}
"ProductDir"="c:\Program Files\Microsoft Visual Studio 9.0\"{BR`}
>> See also: [http://community.sharpdevelop.net/forums/p/8274/23244.aspx](http://community.sharpdevelop.net/forums/p/8274/23244.aspx){BR}

**Support from the Forum:**{BR}
[http://community.sharpdevelop.net/tags/compact+framework/default.aspx](http://community.sharpdevelop.net/tags/compact+framework/default.aspx)

**Use the Emulator**{BR}
* You can download the latest emulator for free [Microsoft Device Emulator 3.0](http://www.microsoft.com/downloads/details.aspx?familyid=A6F6ADAF-12E3-4B2F-A394-356E2C2FB114&displaylang=en#filelist)
* You must also download some Operating System images. (eg: [Windows Mobile 6](http://www.microsoft.com/downloads/details.aspx?familyid=38C46AA8-1DD7-426F-A913-4F370A65A582&displaylang=en) Pocket PC Images.
* And run it from: drive:\Program Files\Microsoft Device Emulator\1.0
