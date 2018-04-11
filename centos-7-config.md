This script will configure your Centos 7 OS to run container based applications like Rancher 2.0 or Openshift.

```shell  
sudo sed -i 's/enforcing/permissive/g' /etc/selinux/config

sudo systemctl stop firewalld
sudo systemctl disable firewalld

sudo yum -y update

sudo yum install -y yum-utils \
  device-mapper-persistent-data \
  lvm2

sudo yum-config-manager \
  --add-repo \
  https://download.docker.com/linux/centos/docker-ce.repo

sudo yum install -y --setopt=obsoletes=0 \
docker-ce-17.03.2.ce-1.el7.centos \
docker-ce-selinux-17.03.2.ce-1.el7.centos

sudo systemctl enable docker
sudo systemctl start docker

sudo yum -y install ntp
sudo systemctl enable ntpd.service
sudo systemctl start ntpd.service
```
