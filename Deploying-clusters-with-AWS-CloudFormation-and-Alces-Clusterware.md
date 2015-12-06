#Deploy an Alces Clusterware research environment using AWS CloudFormation
The following steps will provide you with an Alces Clusterware SGE cluster complete with Gridware applications using AWS. The cluster is comprised of a single user accessible login node and 5 compute nodes, with customisable instance types.

**Prerequisites**
* An AWS account/user with permissions to create additional IAM users
* Access to an Alces Clusterware AMI

The following CloudFormation stack file is used in both deployment methods, download the below stack file to your workstation: 

```
https://gist.githubusercontent.com/vlj91/c2d257d575bf8be02bc4/raw/64e40263d6d78ea0242250d7cef37b4210751dea/stack.json
```

##Deploying via AWS web interface
1. Navigate to the CloudFormation console
2. Click `Create Stack`
3. Select `Upload a template to Amazon S3` and choose the previously saved `.json` file
4. Click `Next`
5. Edit the below configurable variables:

**Setting** | **Description**
--- | ---
`Stack name` | Enter a stack name - this is a unique name to identity the resource creation within your AWS account
`AdminKey` | Select the AWS key appropriate to the administrator user - used for sudo access on the cluster
`ClusterName` | Select the name for your cluster
`ClusterUser` | Select a username for the cluster user - e.g. `fredflinstone`
`ClusterUserKey` | If providing the cluster to a user other than yourself - enter the public SSH key in full format, e.g. `ssh-rsa 1234 user@mail`
`ClusterUUID` | Enter a cluster unique ID - can be left as default setting
`ClusterwareDepots` | Select a Gridware depot to install
`ClusterwareToken` | Enter a Clusterware unique token - can be left as default setting
`ComputeType` | Select the instance type for the deployed compute nodes
`InstanceType` | Select the instance type for the Clusterware master node
`NetworkCIDR` | Enter the IP address range of your workstation IP to limit access to the environment - leave default if unknown

Click `Next`, and `Next` again to begin creating your stack. Once complete - the `Outputs` tab will display the cluster login nodes public IP address. 

##Deploying via AWS CLI tools
