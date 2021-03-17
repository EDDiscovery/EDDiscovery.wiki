EDD may run on a MAC, with reservations.  No speech is available. Some UI elements may be a little different.

This page is awaiting confirmation that it works.

# Building EDD on Mac

You need Mono, which is a c# solution for Mac.

From https://www.mono-project.com/docs/getting-started/install/mac/ is instructions on how to do this.  Install Mono on the Macintosh.

You also need Git installed https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

Then check out EDD, in your home folder:

```
git clone https://github.com/EDDiscovery/EDDiscovery.git
cd EDDiscovery
git submodule init
git submodule update
nuget restore
chmod /x+ monobuild
./monobuild
cd EDDiscovery/bin/Release
mono --debug EDDiscovery.exe
```

The appfolder is present under ~/.local/share/EDDiscovery

