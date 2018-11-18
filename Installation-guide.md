Build for supported platforms are available on our [wepbage](http://radio.pw-sat.pl/communication/desktopsoftware).

# Linux ![linux-icon_24](https://user-images.githubusercontent.com/8562400/45216658-a73be800-b2a1-11e8-8ac7-099348306505.png)

#### Supported platforms

Currently we support (and test on) 64-bit:
* Ubuntu 16.04 - 18.04
* Debian Stable, Testing

We know that users successfully use the application on:
* Arch ([[AUR package available|Notes-for-specific-Linux-distros#installation-on-arch]] [pw-sat2-gs](https://aur.archlinux.org/packages/pw-sat2-gs/))
* Fedora (see [[known issue with Audio In|Troubleshooting#ssb-usb-audio-in-on-fedora-issue]])

    
However the application is expected to work on most of 64-bit Linux distros.


If you're unsure on your OS architecture use `arch` command in terminal to determine if you're running OS with 64-bit architecture.
   

#### Running

1. Download file for your platform and extract files from archive - it should contain files and folders like in following picture:   

 ![image](https://user-images.githubusercontent.com/6267528/44962687-289f1d80-af24-11e8-98ba-93b3a4618bfb.png)

2. Run a file `PW-Sat2_Ground_Station` by a double-click. After a while main window of applications is expected to pop up:

![image](https://user-images.githubusercontent.com/6267528/44962751-cf83b980-af24-11e8-8c75-c8846485eb3c.png)




#### Debugging

In case of any problem run `PW-Sat2_Ground_Station` in terminal to see debug output:
```
cd pw-sat2-gs
./PW-Sat2_Ground_Station
```

# Windows ![system-windows-icon_24](https://user-images.githubusercontent.com/8562400/45216689-bb7fe500-b2a1-11e8-9d66-235e54d47b32.png)

#### Supported platforms

The application is tested on Windows 10 64-bit.
However our users successfully uses it on Windows 7 and Windows 8/8.1.

#### Running

1. Download file for your platform and extract files from archive - it should contain files and folders like in following picture:   

![image](https://user-images.githubusercontent.com/6267528/45100810-6cfc0a80-b12a-11e8-9657-b6783a3c4c84.png)

2. Run a file `Run_PW-Sat2_Ground_Station.vss` by a double-click. Accept following window:

![image](https://user-images.githubusercontent.com/6267528/45100841-8309cb00-b12a-11e8-80fd-6042ecd8b17c.png)

After a while main window of applications is expected to show up.

3. When demodulator or signal source is opened for first time you have to grant access to use ZeroMQ:

![image](https://user-images.githubusercontent.com/6267528/45101157-278c0d00-b12b-11e8-9853-611fb9e945ed.png)

