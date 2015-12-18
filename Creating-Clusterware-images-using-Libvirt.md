#How to create a Clusterware-ready CentOS images
##Use a virtual machine host or set up a new one
* CentOS 7 Libvirt host setup (manual)

```bash
yum groupinstall -y virtualization-platform virtualisation-tools
systemctl enable libvirtd
systemctl start libvirtd
```

* CentOS 7 Libvirt host setup (cloud-init, deploy on OpenStack)

```
#cloud-config
package_upgrade: true 
packages:
 - libguestfs
 - libguestfs-tools
 - virt-manager
 - libvirt
 - kvm
 - virt-install
 - qemu-kvm
 - virt-viewer
runcmd:
 - [ systemctl, restart, libvirtd ]
```

##Begin image creation
* CentOS 6 image

```bash
virt-install --connect=qemu:///system \
--network=bridge:dmz \
--name=centos6 \
--disk path=/opt/vm/centos6.qcow2,format=qcow2,size=10,cache=none \
--ram 1024 \
--vcpus 1 \
--check-cpu \
--accelerate \
--os-type linux \
--location=http://mirror.i3d.net/pub/centos/6/os/x86_64/ \
--extra-args='console=ttyS0,115200n8 serial edd=off' \
--graphics none
```

* CentOS 7 image

```bash
virt-install --connect=qemu:///system \         
--network=bridge:dmz \
--name=centos7 \
--disk path=/opt/vm/centos7.qcow2,format=qcow2,size=10,cache=none \
--ram 1024 \
--vcpus 1 \
--check-cpu \
--accelerate \
--os-type linux \
--location=http://mirror.i3d.net/pub/centos/7/os/x86_64/ \
--extra-args='console=ttyS0,115200n8 serial edd=off' \
--graphics none
```

* Run through the install steps - customising settings to your location (time/date etc.)
  * Leave disk partition settings standard
  * Set any root password, will be later removed

##Configure the image
###CentOS 6 configuration

```bash
chkconfig firstboot off
yum install -y http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
yum install -y cloud-utils cloud-init parted git
cd /tmp
git clone https://github.com/flegmatik/linux-rootfs-resize.git
cd linux-rootfs-resize
./install
# add a new line under cloud_init_modules in /etc/cloud/cloud.cfg: 
#- resolv-conf
cat << EOF >> /etc/cloud/cloud.cfg
growpart:
  mode: auto
  devices: ['/']
  ignore_growroot_disabled: false
EOF
echo "NOZEROCONF=yes" >> /etc/sysconfig/network
yum -y update
yum -y install vim
export alces_OS=el6
curl -sL http://git.io/clusterware-installer | /bin/bash
PATH=/opt/clusterware/bin:$PATH
alces handler enable clusterable
alces handler enable flight
alces handler enable cluster-gridware
alces handler enable session-firewall
alces handler enable cluster-nfs
alces handler enable cluster-sge
alces handler enable taskable
alces session enable gnome
rm -rf /var/lib/cloud/
mkdir /var/lib/cloud
rm -fv /etc/ssh/ssh_host_*
rm -rf /home/centos/*
cat << 'EOF' > /etc/cloud/templates/hosts.rhel.tmpl
# The following lines are desirable for IPv4 capable hosts
127.0.0.1 ${fqdn} ${hostname}
127.0.0.1 localhost.localdomain localhost
127.0.0.1 localhost4.localdomain4 localhost4

# The following lines are desirable for IPv6 capable hosts
::1 ${fqdn} ${hostname}
::1 localhost.localdomain localhost
::1 localhost6.localdomain6 localhost6
EOF
echo 'manage_etc_hosts: true' >> /etc/cloud/cloud.cfg
sed -e 's/^SELINUX=enforcing.*/SELINUX=disabled/g' -i /etc/selinux/config
chkconfig NetworkManager off
yum clean all
passwd -l root
echo "PermitRootLogin no" >> /etc/ssh/sshd_config
history -c
shutdown -h now
```

###CentOS 7 configuration

```bash
yum install -y epel-release
yum install -y cloud-utils cloud-init cloud-utils-growpart
echo "NOZEROCONF=yes" >> /etc/sysconfig/network
yum -y update
yum -y install vim
export alces_OS=el7
curl -sL http://git.io/clusterware-installer | /bin/bash
PATH=/opt/clusterware/bin:$PATH
alces handler enable clusterable
alces handler enable flight
alces handler enable cluster-gridware
alces handler enable session-firewall
alces handler enable cluster-nfs
alces handler enable cluster-sge
alces handler enable taskable
alces session enable gnome
rm -rf /var/lib/cloud/
mkdir /var/lib/cloud
rm -fv /etc/ssh/ssh_host_*
rm -rf /home/centos/*
cat << 'EOF' > /etc/cloud/templates/hosts.rhel.tmpl
# The following lines are desirable for IPv4 capable hosts
127.0.0.1 ${fqdn} ${hostname}
127.0.0.1 localhost.localdomain localhost
127.0.0.1 localhost4.localdomain4 localhost4

# The following lines are desirable for IPv6 capable hosts
::1 ${fqdn} ${hostname}
::1 localhost.localdomain localhost
::1 localhost6.localdomain6 localhost6
EOF
echo 'manage_etc_hosts: true' >> /etc/cloud/cloud.cfg
sed -e 's/^SELINUX=enforcing.*/SELINUX=disabled/g' -i /etc/selinux/config
chkconfig NetworkManager off
yum clean all
passwd -l root
echo "PermitRootLogin no" >> /etc/ssh/sshd_config
history -c
shutdown -h now
```

##Prepare the image
* Perform the following steps from the Libvirt host for either CentOS 6 or 7 images

```bash
virt-sysprep -d centos6
virt-sparsify --compress --format qcow2 /opt/vm/centos6.qcow2 /tmp/clusterware-el6.qcow2
# copy to home directory of OpenStack access node
openstack image create \
  --name clusterware-el6 \
  --file clusterware-el6.qcow2 \
  --disk-format qcow2 \
  --container-format bare \
  --is-public true \
  --progress
```                       