#How to run storage benchmarks on your cluster
The following guide will detail how to run storage benchmarks on your cluster to measure: 

* Write performance metrics to: 
  * Shared `/home` NFS storage
  * Local compute node scratch storage
* Read performance metrics from: 
  * Shared `/home` NFS storage
  * Local compute node scratch storage

The following guide will use both the `iozone` GridWare application, as well as the `dd` Linux utility to measure read and write performance of your ClusterWare environment.

1. [Why should I measure the performance of my cluster?](#why-should-i-measure-the-performance-of-my-cluster)
2. [Measuring write performance](#measuring-write-performance)
3. [Measuring read performance](#measuring-read-performance)

##Why should I measure the performance of my cluster?
Public and private Clouds enable you to provision many difference instance types, often suited to different types of workload - for example one type of instance may be significantly more geared towards memory-bound applications. 

The requirements of your applications/tasks should be assessed - noting in particular; maximum memory used per job, CPU requirements (fewer fast cores or many slower cores), GPU requirements and disk I/O requirements. 

Benchmarking your cluster using different compute node instance types will help to achieve an optomised cluster, resulting in faster time-to-results and overall reducing the cost of research if using pay-to-use Clouds. 

##Prerequisites
The following prerequisites must have been met in order to follow this guide: 

* ClusterWare environment deployed
* SSH access to the environment
* `benchmark` GridWare depot installed
* Administrator account access (`alces` user)

##Measuring write performance
The following section will detail how to measure the write performance of both shared storage and local compute node scratch storage using both the `iozone` GridWare application and `dd` Linux utility. 

###Shared `/home` storage performance
The following section will perform write performance tests from both the ClusterWare environment master/login node which hosts the shared `/home` users directory, as well as from a compute node/client. 

####Performance from ClusterWare login node
#####Using the `iozone` GridWare application
To begin - SSH to the login node of your ClusterWare environment as the administrator user and load the `iozone` GridWare application: 

```bash
[alces@login1(awscluster) ~]$ module load apps/iozone
apps/iozone/3.420/gcc-4.4.7
 | -- libs/gcc/system
 |    * --> OK
 |
 OK
```

Next - we will run the `iozone` GridWare application. The test will write a 1GB file to the `alces` user home directory from the cluster login node. 

```bash
[alces-cluster@login1(awscluster) ~]$ iozone -a -s 1G -i0 -r 1M -d.
	Iozone: Performance Test of File I/O
	        Version $Revision: 3.420 $
		Compiled for 64 bit mode.
		Build: linux-AMD64 

	Contributors:William Norcott, Don Capps, Isom Crawford, Kirby Collins
	             Al Slater, Scott Rhine, Mike Wisner, Ken Goss
	             Steve Landherr, Brad Smith, Mark Kelly, Dr. Alain CYR,
	             Randy Dunlap, Mark Montague, Dan Million, Gavin Brebner,
	             Jean-Marc Zucconi, Jeff Blomberg, Benny Halevy, Dave Boone,
	             Erik Habbinga, Kris Strecker, Walter Wong, Joshua Root,
	             Fabrice Bacchella, Zhenghua Xue, Qin Li, Darren Sawyer,
	             Vangel Bojaxhi, Ben England, Vikentsi Lapa.

	Run began: Sat Jan  2 11:49:54 2016

	Auto Mode
	File size set to 1048576 KB
	Record Size 1024 KB
	Command line used: iozone -a -s 1G -i0 -r 1M -d.
	Output is in Kbytes/sec
	Time Resolution = 0.000001 seconds.
	Processor cache size set to 1024 Kbytes.
	Processor cache line size set to 32 bytes.
	File stride size set to 17 * record size.
                                                            random  random    bkwd   record   stride                                   
              KB  reclen   write rewrite    read    reread    read   write    read  rewrite     read   fwrite frewrite   fread  freread
         1048576    1024   25875  170946
```

Initial write speed (MB/sec) | Location | Test run
:---: | :---: | :---:
25.8 | Login node: `/home` | `iozone` write test

The important figure to note is the `write` column (e.g. `25875 Kbytes/sec`), which is the initial write speed with no cache enabled. Note this figure down for future reference. The instance type used for the above test was a `c4.large` instance. 

This test can be performed multiple times to gain an average over time result.

#####Using the `dd` Linux utility
From the ClusterWare environment login node as the `alces` administrator user - we can use the `dd` Linux utility to test the write performance to the shared `/home` directory. 

From the `alces` user home directory (`/home/alces`) - run the following command to write a single 1GB file, similar to the `iozone` application. 

```bash
dd bs=1M count=1024 if=/dev/zero of=/home/alces/testfile conv=fdatasync

```

####Performance from ClusterWare compute node
As the `alces` administrator user, SSH to any of the available compute nodes within your environment (or use `qrsh` if part of an SGE scheduler environment). 

Repeat the `iozone` and `dd` commands used previously on the ClusterWare login node to repeat the tests on the chosen compute node. 

#####Testing performance from multiple compute nodes in parallel
The write performance of multiple compute nodes to the shared `/home` directory hosted on the ClusterWare login node can be tested using the `psdh` utility. 

From your ClusterWare environment login node - run the following to run the `dd` write utility on each of the compute nodes: 

```bash
pdsh -g nodes 'dd bs=1M count=1024 if=/dev/zero of=/home/alces/testfile.$HOSTNAME conv=fdatasync'
```

##Measuring write performance
The following section will detail how to measure the read performance of both shared storage and local compute node scratch storage using both the `iozone` GridWare application and `dd` Linux utility. 

###Shared `/home` storage write performance
The following section will perform write performance tests from both the ClusterWare environment master/login node which hosts the shared `/home` users directory, as well as from a compute node/client. 

####Performance from ClusterWare login node
#####Using the `iozone` GridWare application
To begin - SSH to the login node of your ClusterWare environment as the administrator user and load the `iozone` GridWare application: 

```bash
[alces@login1(awscluster) ~]$ module load apps/iozone
apps/iozone/3.420/gcc-4.4.7
 | -- libs/gcc/system
 |    * --> OK
 |
 OK
```

Next - we will run the `iozone` GridWare application. The test will write a 1GB file, then read it back from the cluster login node. 

```bash
```

Initial write speed (MB/sec) | Location | Test run
:---: | :---: | :---:
25.8 | Login node: `/home` | `iozone` read test

This test can be performed multiple times to gain an average over time result.

#####Using the `dd` Linux utility
From the ClusterWare environment login node as the `alces` administrator user - we can use the `dd` Linux utility to test the read performance to the shared `/home` directory. 

From the `alces` user home directory (`/home/alces`) - run the following command to read a single 1GB file, similar to the `iozone` application. 

```bash
dd bs=1M count=1024 if=/dev/zero of=/home/alces/testfile conv=fdatasync

```
