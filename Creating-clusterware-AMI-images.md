#WIP commands run on clean Centos 6 (with updates) HVM image to create base clusterware test AMI

```
yum -y update
yum -y install vim
curl -sL http://git.io/clusterware-installer | sudo alces_OS=el6 /bin/bash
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