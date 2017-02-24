# Create and configure the system
The following procedures outline the steps required to build and configure a pfSense 2.3 package building system.  It is assumed the reader is comfortable with virtualization software and the *nix command line.

## Virtual Environment
Unless you are running a FreeBSD 10.3 OS as your host system, you will have to download and configure a virtual environment.  I chose to use [VirtualBox](https://www.virtualbox.org/) virtualizer software for this project because it is freely available as Open Source Software.

Once you have downloaded and installed the appropriate binaries for your host system, the fastest approach is to create a new FreeBSD guest virtual machine with an .vhd image.  The VM image for FreeBSD 10.3-RELEASE can be [downloaded here](https://download.freebsd.org/ftp/releases/VM-IMAGES/10.3-RELEASE/amd64/Latest/).  Download and unpack the image to a suitable location.  When creating a new BSD VM, during the storage stage, rather than creating a new disk image, select the downloaded file FreeBSD-10.3-RELEASE-amd64.vhd.  Before starting the new VM, you may want to configure the network adaptor.  I set mine to bridge to the host machine physical adapter, but you may want to do things differently depending on your network environment.




