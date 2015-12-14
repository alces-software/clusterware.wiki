#Deploy an Alces Clusterware research environment using OpenStack Heat
The following steps will provide you with an Alces Clusterware SGE cluster complete with Gridware applications and all required OpenStack networking services. The cluster is comprised of a single user accessible login node and 5 compute nodes, with customisable compute node instance types.

**Prerequisites**
* An OpenStack user with appropriate permissions/resource quota to create networks and virtual machines
* Access to an Alces Clusterware image

The following Heat template file is used in both deployment methods, download the below heat file to your workstation: 

```
https://gist.githubusercontent.com/vlj91/5e9d4b266726c340c0b2/raw/fd4be3ad9ca407e931224bd651774d308e309458/cluster.yaml
```

##Deploying via OpenStack web interface
1. Navigate to the OpenStack dashboard
2. Navigate to `Orchestration->Stacks`
3. Click the `Launch Stack` button
4. Select the previously downloaded `.yaml` file
5. Leave the Environment file blank
6. Complete the form with the following options: 

**Setting** | **Description**
--- | --- 
**Rollback enabled** | Select yes
**`cluster_name`** | Set a name for the environment
**`cluster_type`** | Select el6 or el7 variant
**`user_key`** | Enter the name of a valid OpenStack key-pair
**`compute_number`** | Select the number of compute nodes to deploy
**`compute_flavour`** | Select the instance type for the deployed compute nodes

When the stack has finished creating - the *Outputs* section will provide you withe login nodes public network IP address, used for user access together with the previously defined key-pair.

##Deploying via command-line
Once authenticated to Keystone - run the following command, customising any user parameters, to deploy the stack: 

```bash
heat stack-create \
  -u https://raw.githubusercontent.com/alces-software/clusterware-deployment-methods/master/openstack-heat/openstack-cluster.yaml \
  -t 60 \
  --enable-rollback \
  -P cluster_name=hpc1,cluster_user=alces-cluster,cluster_user_key="ssh-rsa 1234 user@local",admin_key=alces,cluster_type=clusterware-el6,compute_number=3,compute_flavour=m1.small \
  stack1
```