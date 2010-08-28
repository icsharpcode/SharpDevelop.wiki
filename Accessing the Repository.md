We have set up a [build server for SharpDevelop](http://build.sharpdevelop.net/), so you don't need to use [Git](http://git-scm.com/) to test the latest version.

We are using [GitHub](http://github.com/icsharpcode/sharpdevelop). For Windows, we recommend using [msysgit](http://code.google.com/p/msysgit/) and [TortoiseGit](http://code.google.com/p/tortoisegit/).

Take a look at [our github page](http://github.com/icsharpcode/sharpdevelop) to see how to connect to the repository.
For simple read-only access, you should be able to use

`git clone git://github.com/icsharpcode/sharpdevelop.git`

The history in the git repository goes back to SharpDevelop 2.0 (take a look at the tags and branches to find old versions).

For SharpDevelop 1.1, you can still access our old Subversion repository:

`svn co svn://sharpdevelop.net/fidalgo/trunk SharpDevelop`

After the initial git clone, you can keep up to date by issuing the following command:

`git pull`

Be warned these versions will often not work properly. Use this code at your own risk. To build SharpDevelop from source code, perform the following steps:

1. Run **clean.bat** to ensure that obsolete files won't cause trouble
2. Run **releasebuild.bat** to create a new set of executables (if you want to have more info in case of trouble, run **debugbuild.bat**)

To be notified of new checkins, please subscribe to the mailing list fed by our subversion commit-hook:

[https://lists.sourceforge.net/lists/listinfo/sharpdevelop-commit](https://lists.sourceforge.net/lists/listinfo/sharpdevelop-commit)

When discussing repository builds in the [forums](http://community.sharpdevelop.net/forums/), please always specify the revision you are using.

For browsing the SVN repository, take a look at [FishEye](http://fisheye2.atlassian.com/browse/sharpdevelop).

If you want to contribute to SharpDevelop, take a look at [[how to set up git|How To Set Up Git]] -- that page deals with creating the SSH keys necessary to push to github. If you want to contribute some patches to SharpDevelop, you can use github to fork the SharpDevelop repository, commit your changes there and then send us a pull request.
If you plan on doing this, please also read [[Joining the team|Joining the Team]] so that we get the legal issues sorted out and can accept your patches.
