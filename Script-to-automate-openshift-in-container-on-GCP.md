Use the following script as part of a GCP Template to automate the config and install of Openshift for dev testing. It can also be used as is on a minimal centos 7 VM to install and run openshift for development testing.

```shell
sudo yum -y install docker

sudo tee -a /etc/sysconfig/docker <<-'EOF'
INSECURE_REGISTRY='--insecure-registry 172.30.0.0/16'
EOF

sudo systemctl restart docker

sudo yum -y install wget curl

wget https://github.com/openshift/origin/releases/download/v3.9.0/openshift-origin-client-tools-v3.9.0-191fece-linux-64bit.tar.gz

tar xzf openshift-origin-client-tools-v3.9.0-191fece-linux-64bit.tar.gz

sudo mv openshift-origin-client-tools-v3.9.0-191fece-linux-64bit/oc /usr/bin

sudo mkdir /mydata

tee ~/ocup.sh <<-'EOF'
#!/bin/bash
public_ip=`curl http://myip.dnsomatic.com`
sudo oc cluster up --create-machine=false --host-data-dir=/mydata --metrics=true --public-hostname=$public_ip --routing-suffix=$public_ip.xip.io
EOF

chmod +x ~/ocup.sh

~/ocup.sh