#commands run on clean Centos 6 (with updates) HVM image to create base clusterware test AMI

```
yum -y update
yum -y install vim
 export alces_OS=el6
  export alces_DISABLE_SPINNER=true
  curl -sL http://git.io/clusterware-installer | /bin/bash
  PATH=/opt/clusterware/bin:$PATH
  alces handler enable clusterable
  alces handler enable cluster-gridware
  alces handler enable cluster-nfs
  alces handler enable cluster-sge
  alces handler enable taskable
  alces session enable gnome
rm -rf /var/lib/cloud/
mkdir /var/lib/cloud
rm -fv /etc/ssh/ssh_host_*
rm -rf /home/centos/*
yum clean all
history -c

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
```