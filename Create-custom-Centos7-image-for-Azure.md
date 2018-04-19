Source material:

https://docs.microsoft.com/en-us/azure/virtual-machines/linux/create-upload-centos#centos-70

https://docs.microsoft.com/en-us/azure/virtual-machines/linux/upload-vhd#option-1-upload-a-vhd


```shell
ip addr
```

connect via putty

sudo vi /etc/sysconfig/network

and add the following text:


NETWORKING=yes
HOSTNAME=localhost.localdomain

sudo vi /etc/sysconfig/network-scripts/ifcfg-eth0 

and add the following text:

DEVICE=eth0
ONBOOT=yes
BOOTPROTO=dhcp
TYPE=Ethernet
USERCTL=no
PEERDNS=yes
IPV6INIT=no
NM_CONTROLLED=no

sudo ln -s /dev/null /etc/udev/rules.d/75-persistent-net-generator.rules

sudo vi /etc/yum.repos.d/CentOS-Base.repo

Replace the /etc/yum.repos.d/CentOS-Base.repo file with the following repositories. This will also add the [openlogic] repository that includes packages for the Azure Linux agent:

[openlogic]
name=CentOS-$releasever - openlogic packages for $basearch
baseurl=http://olcentgbl.trafficmanager.net/openlogic/$releasever/openlogic/$basearch/
enabled=1
gpgcheck=0

[base]
name=CentOS-$releasever - Base
#mirrorlist=http://mirrorlist.centos.org/?release=$releasever&arch=$basearch&repo=os&infra=$infra
baseurl=http://olcentgbl.trafficmanager.net/centos/$releasever/os/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

#released updates
[updates]
name=CentOS-$releasever - Updates
#mirrorlist=http://mirrorlist.centos.org/?release=$releasever&arch=$basearch&repo=updates&infra=$infra
baseurl=http://olcentgbl.trafficmanager.net/centos/$releasever/updates/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

#additional packages that may be useful
[extras]
name=CentOS-$releasever - Extras
#mirrorlist=http://mirrorlist.centos.org/?release=$releasever&arch=$basearch&repo=extras&infra=$infra
baseurl=http://olcentgbl.trafficmanager.net/centos/$releasever/extras/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

#additional packages that extend functionality of existing packages
[centosplus]
name=CentOS-$releasever - Plus
#mirrorlist=http://mirrorlist.centos.org/?release=$releasever&arch=$basearch&repo=centosplus&infra=$infra
baseurl=http://olcentgbl.trafficmanager.net/centos/$releasever/centosplus/$basearch/
gpgcheck=1
enabled=0
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

sudo yum clean all

sudo yum -y update

sudo vi /etc/default/grub

GRUB_CMDLINE_LINUX="rootdelay=300 console=ttyS0 earlyprintk=ttyS0 net.ifnames=0"

sudo grub2-mkconfig -o /boot/grub2/grub.cfg

sudo yum -y install python-pyasn1 WALinuxAgent
sudo systemctl enable waagent

sudo vi /etc/waagent.conf

ResourceDisk.Format=y
ResourceDisk.Filesystem=ext4
ResourceDisk.MountPoint=/mnt/resource
ResourceDisk.EnableSwap=y
ResourceDisk.SwapSizeMB=2048    ## NOTE: set this to whatever you need it to be.

sudo waagent -force -deprovision
export HISTSIZE=0
logout

Convert vhdx disk to fixed size VHD in preparation to upload to Azure.

Use the following commands to upload to Azure:

az group create --name myResourceGroup --location eastus

az storage account create --resource-group myResourceGroup --location eastus --name mystorageaccountazlinux --kind Storage --sku Standard_LRS

az storage account keys list --resource-group myResourceGroup --account-name mystorageaccountazlinux

Copy key1 value like the one below and use it to replace the --account-key value of future commands:

key1 = ThgVgElgNyMIS8vcMOBHv4B2C4Bsq26NHN+NuC0gMQG+oQV70WHd/Jt9XTIjUrD7ltoJn1t7szlJ2ifwvon1vA==

az storage container create --account-name mystorageaccountazlinux --name mydisks

az storage blob upload --account-name mystorageaccountazlinux --account-key ThgVgElgNyMIS8vcMOBHv4B2C4Bsq26NHN+NuC0gMQG+oQV70WHd/Jt9XTIjUrD7ltoJn1t7szlJ2ifwvon1vA== --container-name mydisks --type page --file C:\tmp\centos7azure.vhd --name myCentos7Disk.vhd

az disk create --resource-group myResourceGroup --name myManagedDisk --source https://mystorageaccountazlinux.blob.core.windows.net/mydisks/myCentos7Disk.vhd

az vm create --resource-group myResourceGroup --location eastus --name myNewVM --os-type linux --attach-os-disk myManagedDisk