```shell
sudo sed -i 's/enforcing/permissive/g' /etc/selinux/config

sudo systemctl stop firewalld
sudo systemctl disable firewalld

sudo yum -y update

sudo yum install centos-release-gluster
yum install glusterfs-server
systemctl enable glusterd
systemctl start glusterd

sudo mkfs.xfs -i size=512 /dev/sdb
sudo mkdir -p /data/brick1

sudo tee -a /etc/fstab <<-'EOF'
/dev/sdb /data/brick1 xfs defaults 1 2
EOF

mount -a && mount