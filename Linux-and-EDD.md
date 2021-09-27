EDD will run in Linux, with reservations.  No speech is available. Some UI elements may be a little different.

[[/images/oFnc39M.png|]]

# Building EDD on Linux.

You need Mono, which is a c# solution for Linux.

From https://www.mono-project.com/download/stable/#download-lin-debian is instructions on how to do this, for Debian. Instructions for other Linuxes are present on this page.

```
sudo apt update
sudo apt install apt-transport-https dirmngr gnupg ca-certificates
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
echo "deb https://download.mono-project.com/repo/debian stable-buster main" | sudo tee /etc/apt/sources.list.d/mono-official-stable.list
sudo apt install mono-complete
sudo apt install nuget
```

Then check out EDD, in your home folder:
```
git clone https://github.com/EDDiscovery/EDDiscovery.git
cd EDDiscovery
git checkout master
git submodule init
git submodule update
nuget restore
chmod /x+ monobuild
./monobuild
cd EDDiscovery/bin/Debug
mono --debug EDDiscovery.exe
```

The appfolder is present under ~/.local/share/EDDiscovery

# Updating to the latest master tip

```
cd EDDiscovery
git fetch
git checkout master
git pull
git submodule update
```
# Known issues

* Sorting always sorts alphabetically - this is a MONO issue
* Moving the tabs around makes them disapear - obv a difference between windows and MONO.


