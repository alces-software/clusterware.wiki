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

# userdata.master
```
#cloud-config
hostname: login1
fqdn: login1.mycluster.alces.network
manage_etc_hosts: true
write_files:
- content: |
    cluster:
      uuid: '7b4249e8-637a-11e5-a343-7831c1c0e63c'
      role: 'master'
      tags:
        foo: bar
      quorum: 4
      service_url: https://flight.alces-software.com
    instance:
      users:
      - username: steve
        uid: 509
        group: steve
        gid: 509
        groups:
          - gridware
          - admins:388
        ssh_public_key: |
          ssh-rsa XXX
  owner: root:root
  path: /opt/clusterware/etc/config.yml
  permissions: '0644'
```

# userdata.slave
```
#cloud-config
hostname: node01
fqdn: node01.mycluster.alces.network
manage_etc_hosts: true
write_files:
- content: |
    cluster:
      uuid: '7b4249e8-637a-11e5-a343-7831c1c0e63c'
      role: 'slave'
      master: '10.70.1.239'
      tags:
        foo: bar
      quorum: 4
      service_url: https://flight.alces-software.com
    instance:
      users:
      - username: steve
        uid: 509
        group: steve
        gid: 509
        groups:
          - gridware
          - admins:388
        ssh_public_key: |
          ssh-rsa AAAAB3NzaC1yc2EAAAABIwAAAQEAxOnS0K1/YsHERk1y3I2SKxT2fHM3IJzYtoTpxbRWz2zKP8Zi1P1jLBYoj86EI8GV1KpQN/gi/OHcPiJ1t9vXHlvNsJjX+JOe5/vGWAPk6xG+Pa/jHP6vUQ8FJB1X3S0UcKaPUzkILXsX+Pqs7eIjOGstVcRZ/vLYKzgvnDqSEpwjn5orpViSHFdZlozHX81iMsc5InMbsP2vRyUnSdyRhRV/5fQr/pUV2I4DRIjs+aocyfBi0EkhMP2h6OoXt0rBAJg++QVtjM9B6VoVsV4zRacrAJuWZ3x8OZa56SS7Xe04mtSizeWGAeptECfDkAdJAa8hF1p9yvw8cJfEzze7Uw== markt
  owner: root:root
  path: /opt/clusterware/etc/config.yml
  permissions: '0644'
```