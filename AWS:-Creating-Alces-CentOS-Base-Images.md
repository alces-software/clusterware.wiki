#Creating Alces CentOS Base Images
How to create an Alces CentOS 6/7 base image on AWS. 

1. [Prerequisites](#prerequisites)
2. [Creating a CentOS 6 Alces CentOS Base Image](#creating-a-centos-6-alces-centos-base-image)
3. [Creating a CentOS 7 Alces CentOS Base Image](#creating-a-centos-7-alces-centos-base-image)

#Prerequisites
* AWS account with appropriate privileges (preferably root account)
* Existing VPC created with internet access
* Existing AWS keypair

##Creating a CentOS 6 Alces CentOS Base Image
###Initial instance creation
1. From the AWS EC2 `Instances` console - launch a new instance using the `CentOS 6 (with updates) HVM` public AMI. When creating the instance, use the following options during the creation wizard: 
  * **`Step 2:`** Select an `EBS-Optimized` instance type, e.g. `m4.xlarge` 
  * **`Step 3:`** Select the appropriate VPC and enable a public IP address. Leave other settings default.
  * **`Step 4:`** Add an additional volume with default settings. Select `Delete on Termination` for both volumes.
  * **`Step 5:`** Name the instance if required.
  * **`Step 6:`** Select or create a `Security Group` with no restrictions (all ports inbound/outbound open to all sources). 
  * **`Step 7:`** Check the settings applied are correct and select `Launch`. 
  * **`Step 8:`** Select an Amazon keypair to use for the administrator user.
2. Once the instance has launched - note down the `Public IP address` - this will be used for access via SSH in the following steps.

###Instance configuration
1. Log in via SSH to the newly created instance, using the `centos` user and the AWS keypair previously selected, e.g.: 
  * `ssh -i ~/.ssh/my_aws_keypair.pem centos@50.0.0.50`
2. Change to the root user: `sudo su -`
3. Format the additional EBS volume previously created as `ext4`
  * `mkfs.ext4 /dev/xvdb`
  * Note: check that the secondary EBS volume is attached to `/dev/xvdb` before running - this can be checked with `fdisk -l`
4. Perform initial system configuration: 
  * `curl https://s3-eu-west-1.amazonaws.com/clusterware/alces-centos/el6/aws-alces-el6.sh | /bin/bash`
5. Update the Alces Imageware version in `/etc/alces-imageware.yaml` 
6. Make a copy of the system to the secondary EBS volume. Note - this can take a long time depending on instance size and EBS volume settings. 
  * `dd bs=65536 if=/dev/xvda of=/dev/xvdb`

###AMI creation
1. From the AWS EC2 console - navigate to the `Volumes` tab. Select the secondary EBS volume (attached to `/dev/sdb`) and select `Create Snapshot`. 
  * Enter the Alces-CentOS version in the `Name` field
  * Select `Create`
  * Note - the snapshot creation process can take a long time
2. Once the snapshot has finished creating (view the status in the `EC2 Snapshots` console) - right click the snapshot and select `Create Image`.
  * Enter `alces-centos6-base-X.X.X` in the `Name` field
  * Select `Hardware-assisted virtualization` in `Virtualization type` field
  * Select `Delete on Termination` for the root volume
  * Leave other settings default
3. Select `Create` and wait for the AMI to create. The status can be viewed from the EC2: AMIs tab in the AWS console. 
4. Your Alces CentOS 6 base image is now ready for use. Note down the ami ID for later use. 

##Creating a CentOS 7 Alces CentOS Base Image
###Initial instance creation
1. From the AWS EC2 `Instances` console - launch a new instance using the `CentOS 7 (with updates) HVM` public AMI. When creating the instance, use the following options during the creation wizard: 
  * **`Step 2:`** Select an `EBS-Optimized` instance type, e.g. `m4.xlarge` 
  * **`Step 3:`** Select the appropriate VPC and enable a public IP address. Leave other settings default.
  * **`Step 4:`** Add an additional volume with default settings. Select `Delete on Termination` for both volumes.
  * **`Step 5:`** Name the instance if required.
  * **`Step 6:`** Select or create a `Security Group` with no restrictions (all ports inbound/outbound open to all sources). 
  * **`Step 7:`** Check the settings applied are correct and select `Launch`. 
  * **`Step 8:`** Select an Amazon keypair to use for the administrator user.
2. Once the instance has launched - note down the `Public IP address` - this will be used for access via SSH in the following steps.

###Instance configuration
1. Log in via SSH to the newly created instance, using the `centos` user and the AWS keypair previously selected, e.g.: 
  * `ssh -i ~/.ssh/my_aws_keypair.pem centos@50.0.0.50`
2. Change to the root user: `sudo su -`
3. Format the additional EBS volume previously created as `xfs`
  * `mkfs -t xfs /dev/xvdb`
  * Note: check that the secondary EBS volume is attached to `/dev/xvdb` before running - this can be checked with `fdisk -l`
4. Perform initial system configuration: 
  * `curl https://s3-eu-west-1.amazonaws.com/clusterware/alces-centos/el6/aws-alces-el6.sh | /bin/bash`
5. Update the Alces Imageware version in `/etc/alces-imageware.yaml` 
6. Make a copy of the system to the secondary EBS volume. Note - this can take a long time depending on instance size and EBS volume settings. 
  * `dd bs=65536 if=/dev/xvda of=/dev/xvdb`

###AMI creation
1. From the AWS EC2 console - navigate to the `Volumes` tab. Select the secondary EBS volume (attached to `/dev/sdb`) and select `Create Snapshot`. 
  * Enter the Alces-CentOS version in the `Name` field
  * Select `Create`
  * Note - the snapshot creation process can take a long time
2. Once the snapshot has finished creating (view the status in the `EC2 Snapshots` console) - right click the snapshot and select `Create Image`.
  * Enter `alces-centos6-base-X.X.X` in the `Name` field
  * Select `Hardware-assisted virtualization` in `Virtualization type` field
  * Select `Delete on Termination` for the root volume
  * Leave other settings default
3. Select `Create` and wait for the AMI to create. The status can be viewed from the EC2: AMIs tab in the AWS console. 
4. Your Alces CentOS 6 base image is now ready for use. Note down the ami ID for later use. 

#What comes next?
* [Create an Alces ClusterWare CentOS 6 AMI](#)
* [Create an Alces ClusterWare CentOS 7 AMI](#)
