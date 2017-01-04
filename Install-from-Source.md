This has been tested on a fresh install of Debian Jessie.



Install dependancies:

```bash
sudo apt-get install git-core python-pycurl python-egenix-mxtexttools genisoimage rpm make python-dev build-essential gettext libpython2.7-dev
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