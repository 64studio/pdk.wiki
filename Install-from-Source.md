PDK Install from Source


```shell
$ sudo apt-get install git-core python-pycurl smartpm-core python-egenix-mxtexttools genisoimage rpm make
    
$ sudo rm /usr/local/lib/python2.7/dist-packages/smart/ -rf

$ sudo apt-get install python-dev build-essential gettext
$ git clone https://github.com/64studio/smart.git
$ cd smart
$ python setup.py build
$ sudo python setup.py install
$ cd ..

$ wget -O pdk_1.0.0_all.deb https://github.com/64studio/pdk/blob/master/packages/debian/jessie/pdk_1.0.0_all.deb?raw=true
$ sudo dpkg -i pdk_1.0.0_all.deb

$ git clone https://github.com/64studio/pdk.git
$ cd pdk
$ sudo rm /usr/local/lib/python2.7/dist-packages/pdk/ /usr/local/lib/python2.7/dist-packages/picax/ -rf
$ sudo python setup.py install
```



This is useful when temporary testing changes.

`sudo rm /usr/local/lib/python2.7/dist-packages/pdk/ /usr/local/lib/python2.7/dist-packages/picax/ -rf; sudo python setup.py install`