This has been tested on a fresh install of Debian Jessie.



Install dependancies:

```bash
sudo apt-get install git-core python-pycurl python-egenix-mxtexttools genisoimage rpm make python-dev build-essential gettext libpython2.7-dev python-apt
mkdir ~/src && cd ~/src
```

Install our modified version of Smart:

```bash
git clone https://github.com/64studio/smart.git
cd smart
python setup.py build
sudo python setup.py install
cd ..
```

Install the latest & greatest PDK source:

```bash
git clone https://github.com/64studio/pdk.git
cd pdk
sudo python setup.py install
cd ..
```



This is useful when temporary testing changes.

```bash
sudo rm /usr/local/lib/python2.7/dist-packages/pdk/ /usr/local/lib/python2.7/dist-packages/picax/ -rf; sudo python setup.py install
```


```bash
sudo rm build/ /usr/local/lib/python2.7/dist-packages/pdk/ /usr/local/lib/python2.7/dist-packages/picax/ /usr/local/lib/python2.7/dist-packages/mediagen/ -rf; sudo python setup.py install
```

Build Deb from source (copied from email):
> Did you create the .dpkg file using the scripts, release-pkg.sh?

No, I had forgotten about that script. It was a standard build with:

`dpkg-buildpackage -S -I.git`

(build the source package only, ignore the .git directory)

`pbuilder-dist jessie amd64 update`

(update the jessie base image in pbuilder so that it includes the latest
packages, security updates etc.)

`pbuilder-dist jessie amd64 build ../pdk_1.0.0.dsc`

(build the package in a clean chroot)

If you are not familiar with pbuilder, please see
https://wiki.ubuntu.com/PbuilderHowto and
https://wiki.debian.org/PbuilderTricks

pbuilder isn't necessary when building packages for your own use, but
it's very useful when building packages for other systems because the
results are very reproducible. 




Install `devscripts` and execute `mk-build-deps` from within the source directory for the package (so it can find debian/control).

It will generate a .deb file within the current working directory. Install it via `dpkg -i`, and you will get errors about failed dependencies. `apt-get -f` fixes this.