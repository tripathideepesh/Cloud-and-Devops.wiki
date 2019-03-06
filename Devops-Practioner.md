# Infosec

there are two main terms in information security

AAA- 

Authorization-  provide access, what we are allowed to do

Authentication- Establish identity, corresponds to id and password

auditing - what happened and when ?


CIA

confidentiality - who should see the information

INTEGRITY -  Does the debit always corresponds to credit ?

Availability - is your system available all the time for your clients ?

# Linux Virtualization

### Unix Jails

A chroot on Unix operating systems is an operation that changes the apparent root directory for the current running process and its children. The programs that run in this modified environment cannot access the files outside the designated directory tree. This essentially limits their access to a directory tree and thus they get the name “chroot jail”.

The idea is that you create a directory tree where you copy or link in all the system files needed for a process to run. You then use the chroot system call to change the root directory to be at the base of this new tree and start the process running in that chrooted environment. Since it can’t actually reference paths outside the modified root, it can’t maliciously read or write to those locations.

## Jails Vs VMs

This is a Operating-system-level virtualization and is often used instead of virtual machines to create multiple isolated instances of the host OS. This is a kernel level virtualization and has practically no overhead as compared to Virtual Machines, which are a application layer virtualization, as a result it provides a very good method for creating multiple isolated instances on the same hardware. A virtual machine (VM) is a software implementation of a machine and they often exploit what is know as the Hardware Virtualization to render a virtual images of a working operating system.

## How do i use it?

### CHROOT

The basic command to create a chroot jail is as follows:

chroot /path/to/new/root command
                OR
   chroot /path/to/new/root /path/to/server
                OR
   chroot [options] /path/to/new/root /path/to/server

# Steps to create a mini-jail for the ‘bash’ and the ‘ls’ command

1. Create a directory which will act as the root of the command.

  $ mkdir jailed
  $ cd jailed

2. Create all the essential directories for the command to run:  Depending on your operating system, the required directories may change. Logically, we create all these directories to keep a copy of required libraries. To see what all directories are required, see Step 4.

  $ mkdir -p bin lib64/x86_64-linux-gnu lib/x86_64-linux-gnu

3.Run the ‘which’ command : Run the ‘which’ command to find the location of ls and bash command. After running which command, copy those binaries in the ‘bin’ directory of our jail. Make sure you don’t have any of these commands aliased. From now on, we would be referring to our directory as ‘Jailed’ directory for convenience.

  $ unalias ls          # Required only if you have aliased ls command
  $ unalias bash        # Required only if you have aliased bash command
  $ cp $(which ls) ./bin/
  $ cp $(which bash) ./bin/

4. Copy appropriate libraries/objects : For the executables in our Jailed directory to work we need to copy the appropriate libraries/objects in the JAILED directory. By default, the executable looks at the locations starting with ‘/’. To find the dependencies we use the command ‘ldd’

$ ldd $(which bash)
    linux-vdso.so.1 =>  (0x00007ffc75dd4000)
    libtinfo.so.5 => /lib/x86_64-linux-gnu/libtinfo.so.5 (0x00007f6577768000)
    libdl.so.2 => /lib/x86_64-linux-gnu/libdl.so.2 (0x00007f6577564000)
    libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f657719a000)
    /lib64/ld-linux-x86-64.so.2 (0x000055979f3fd000)

Run the following commands to create appropriate directories.

$ cp /lib/x86_64-linux-gnu/libtinfo.so.5 lib/x86_64-linux-gnu/
$ cp /lib/x86_64-linux-gnu/libdl.so.2 lib/x86_64-linux-gnu/
$ cp /lib/x86_64-linux-gnu/libc.so.6 lib/x86_64-linux-gnu/
$ cp /lib64/ld-linux-x86-64.so.2 lib64/

Similarly for ls,

$ ldd $(which ls)
    linux-vdso.so.1 =>  (0x00007fff4f05d000)
    libselinux.so.1 => /lib/x86_64-linux-gnu/libselinux.so.1 (0x00007f9a2fd07000)
    libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f9a2f93e000)
    libpcre.so.3 => /lib/x86_64-linux-gnu/libpcre.so.3 (0x00007f9a2f6cd000)
    libdl.so.2 => /lib/x86_64-linux-gnu/libdl.so.2 (0x00007f9a2f4c9000)
    /lib64/ld-liux-x86-64.so.2 (0x000055e836c69000)
    libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007f9a2f2ac000)
$ cp /lib/x86_64-linux-gnu/libselinux.so.1 lib/x86_64-linux-gnu/
$ cp /lib/x86_64-linux-gnu/libc.so.6 lib/x86_64-linux-gnu/
$ cp /lib/x86_64-linux-gnu/libpcre.so.3 lib/x86_64-linux-gnu/
$ cp /lib/x86_64-linux-gnu/libdl.so.2 lib/x86_64-linux-gnu/
$ cp /lib64/ld-linux-x86-64.so.2  lib64/
$ cp /lib/x86_64-linux-gnu/libpthread.so.0 lib/x86_64-linux-gnu/
The final directory structure must be similar to this,

![](https://www.geeksforgeeks.org/wp-content/uploads/Chroot-Jail.png)

5. Sudo chroot: Run this command  to change the root to the JAILED directory, along with the path to the shell. By default it will try to load ‘/bin/sh’ shell.

 $  cd ..
  $  sudo chroot jailed /bin/bash
You might face this error while running the chroot command,

chroot: failed to run command `/bin/bash': No such file or directory
This may be due to 2 reasons, either the file does not exist(which is obvious), or when the loading library fails or is not available. Double-Check if the libaries are in correct location.

6. A new shell must pop up: Its our jailed bash. We currently have only 2 commands installed, bash and ls. Fortunately cd and pwd are builtin commands in bash shell, and so you can use them as well.

Roam around the directory, try accessing ‘cd /../’ or something similar. Try to break the jail, probably you won’t be able to. 🙂

To exit from the jail,

      $ exit
The most important and interesting part is that, when you run,

    $ ps aux
and find the process, you’ll find that there is only one process,

root     24958  …  03:21   0:00 /usr/bin/sudo -E chroot jailed/ /bin/bash


### Cgroups - limits what resources processes use

In simple words, cgroups provides:

Resource limiting – groups can be set to not exceed a configured memory limit, which also includes the file system cache

Prioritization – some groups may get a larger share of CPU utilization or disk I/O throughput

Accounting – measures a group’s resource usage, which may be used, for example, for billing purposes

Control – freezing groups of processes, their checkpointing and restarting

Control groups(cgroups) is a Linux kernel feature which limits, isolates and measures resource usage of a group of processes. Resources quotas for memory, CPU, network and IO can be set. These were made part of Linux kernel in Linux 2.6.24.

Though Linux is excellent at handling and sharing available resources between processes, sometimes we want better control over resources.We want to allocate or guarantee a certain amount of resources to a group of processes. We do this with cgroups. This isolates an application/group’s resources.

Suppose we have an application we want to isolate usage for. Lets call it A1. Lets call rest of system as S. We will create a control group and assign resource limits on it: say 3GB of memory limit and 70% of CPU. Then we can add requisite application’s process id to the group and application resource usage now is throttled. Though the application may exceed the limits in normal scenarios, it will be throttled back to pre set limits in case system is facing resource crunch. This makes even more sense when we are handling many VMs running on a machine-have a cgroup for VMs and throttle them individually to a set limit when resource contention happens.

Define the solution to problem

Create a cgroup to handle the allocation

Add applications to the group.

Keep monitoring the group(happens as part of cgroups, we need not handle explicitly)

To install cgroups,

$ sudo apt-get install cgroup-bin cgroup-lite libcgroup1 cgroup-lite

$ sudo apt-get install cgroup-tools

$ sudo apt-get install iotop

If you installed the cgroups but cannot see them mounted at /sys/fs/cgroup, then use these commands,

$ mount -t tmpfs cgroup_root /sys/fs/cgroup

$ mkdir /sys/fs/cgroup/blkio

$ mount -t cgroup -o blkio none /sys/fs/cgroup/blkio

EXAMPLE 1:
We will create a disk-controlled group so that we may run any process with a finite amount of disk read/writes available. i.e. we want to throttle reads and writes done by a process or a group of processes.

STEP 1.
To create a cgroup simply create a directory in /sys/fs/cgroup or if you have a cgroup-tools setup,then we can use them, in the appropriate directory for the the subsystem. The kernel automatically fills the cgroup’s directory with the settings file nodes. Though, it’s recommended to use the cgroup-tools API,

# Switch to root for the rest of the comands
$ sudo su                    

$ cgcreate -g blkio:myapp  OR  mkdir /sys/fs/cgroup/blkio/myapp
This command will create a sub-group “myapp” under the “blkio” system. The Block I/O (blkio) subsystem controls and monitors access to I/O on block devices by tasks in cgroups. Writing values to these files provides controlled access to various resources.
You can check if your group is created, by running the command, lscgroup, which lists all the control groups.



 

$ lscgroup | grep blkio:/myapp
blkio:/myapp
IMPORTANT: These files are not normal files on disk. These are psuedo files and are used directly by kernel to read and modify configuration. Do not open them in a text editor and try to save them. Always use “echo” command to write to them.

Before diving into easy stuff, lets look at the directory structure of the newly created group. Here are some of the important files that we will need for this tutorial to understand the how cgroup works. (Most important ones are highlighted in image)

![](https://cdncontribute.geeksforgeeks.org/wp-content/uploads/Linux-Virtualization-Resource-throttling-using-cgroups.png)


STEP 2.
We create 2 terminal and place them one below the other. Become root user in both the terminals. In the top-terminal we run the iotop utility to monitor the disk I/O,

$ sudo su
$ iotop -o 
While on the below terminal, we create a temporary file of 512 MB using the “dd” command,

$ sudo su
$ dd if=/dev/zero of=~/test_if bs=1M count=512 
In the dd command, “if” represents the input file, “of” is the output file, “bs” is the block size and “count” is the no of times it writes the block.
Once the command finishes, ~/temp_if is created with size 512 MB.
You can see the realtime I/O rates on the top-terminal window.

STEP 3.
Now for our next experiment, we need to make sure that we have flushed all the file system buffers to disk and dropped all the caches so that they do not interfere with our results.

$ free -m
$ sync
$ echo 3 > /proc/sys/vm/drop_caches
$ free -m 
Now, you should see a increase in the available RAM and reduced cache size.

STEP 4.
Now to setup throttling limits, we use the following commands. Say, we would like to set a read/write limit of 5 MB for a process.

From the kernel documentation, you’ll find that, blkio.throttle.read_bps_device and blkio.throttle.write_bps_device accept entries of the format,



 

<major>:<minor> <rates_per_second>

where, major and minor are the values for a particular device, which we want to rate limit. rates_per_second is the maximum rate that can be achieved by the process of that group.

Getting the major and minor numbers is easy. The machine i am working on only has one disk /dev/sda so on running the command, ls -l /dev/sda* I can get the major, minor numbers.

![](https://www.geeksforgeeks.org/wp-content/uploads/linuxvirtualzation2.png)

The highlighted values are the major and minor numbers for my /dev/sda disk.

Now, we write the following values to limit the read rate to 5 Mb/sec

$ echo "8:0 5242880" > /sys/fs/cgroup/blkio/myapp/blkio.throttle.read_bps_device
$ cat /sys/fs/cgroup/blkip/myapp/blkio.throttle.read_bps_device 
Before running the controlled process, we must get an idea of the read speed without any throttling. Read the file that we created earlier, by running this command in the bottom-terminal.

$ dd if=~/test_if of=/dev/null 
STEP 5:
You can see the real time read rates in the top-terminal. After the file creation completes, you can also see the average rate, which is displayed by the dd command.
Flush data to disk and drop all the caches, as shown earlier to avoid any ambiguity in the results.
To run this command under the throttling, we use cgexec

$ cgexec -g blkio:/myapp dd if=~/test_if of=/dev/null 
where, we provide the : name to the -g argument, in this case it is “blkio:myapp”
The rates in the top-teminal should look something similar to this.
![](https://www.geeksforgeeks.org/wp-content/uploads/linuxvirtualzation3.png)

We can see a /cgroup directory created: this is used as mount pint for cgroup virtual filesystems. etc/cgconfig.conf file gives info on what all mounts to expect. All controllers are mounted to /cgroup followed by controller name. eg/- /cgroup/memory.To mount the requisite controllers, run sudo service cgconfig restart .Following this we see directories in /cgroup, each of which can be used to manage a cgroup subsystem.

### creating cgroups

Now that we saw controllers mounted on /cgroup , lets cd into any directory in it ,say, /cgroup/memory and create a subdirectory in it.

mkdir mytest

When we cd into this subdirectory, it will be almost similar to parent directory except for a file, release_agent.Now we have a memory subsystem under cgroup, which has as its child mytestcgroup. Lets create a test function to test our hypothesis of throttling:

#include<iostream>
#include <new>
#include <cstdlib>
int main()
{
int i=0;
char* ptr =NULL;
while(i<50){
if ((ptr =(char*)malloc(1048576)) == NULL) {///1MB allocated
std::cout << "Allocation fails at " << i << "MB\n";
return 0;
}
std::cout << "Allocated "<< i+1 << "MB\n";
i++;
}
std::cout << "Finished allocation";
return 0;
}

Compile and run the above C++ code and we see all 50 MB allocated and final line “Finished allocation” being printed. This was without any memory quota allocated. Let’s cd into cgroup/memory/mytest. And we will set memory limits on both physical memory and swap memory to 2MB by using 2 files: mytest/memory.limit_in_bytes and mytest/memory.memsw.limit_in_bytes respectively. Swap limit is set to enforce a hard limit so that once 2MB memory limit is hit, it wont start consuming swap too.

echo 2097152 > /cgroup/memory/mytest/memory.limit_in_bytes
echo 2097152 > /cgroup/memory/mytest/memory.memsw.limit_in_bytes

Now we can run our above program attached to this memory cgroup using cgexec command.

cgexec -g memory:mytesttest ./<binary_name>

This runs the code in memory testgroup and the process will be killed when it hits 2MB allocation limit.

Like memory, we can have cgroups for CPU, disk IO or network IO and throttle applications according to pre defined limits.


### Namespaces - Limits what resources processes see, namespace gets destroyed when last process in that namespace exits.

namespace for each process to join can be checked at /proc/PID/ns

Linux processes form a single hierarchy, with all processes rooting at init. Usually privileged processes in this tree can trace or kill other processes.Linux namespace enables us to have many hierarchies of processes with their own “subtrees” such that processes in one subtree cant access or even know of those in another.

A namespace wraps a global resource such that it appears to processes in that namespace have their own isolated instance of the said resource. Lets take PID namespace as an example. Without namespace involved, all processes descend hierarchically from PID 1(init). If we create a PID namespace and run a process in it, that first process becomes PID 1 in that namespace. In this case, we wrapped a global system resource(process IDs). The process that creates namespace still remains in parent namespace, but makes its child the root of new process tree.

But this only means that the processes within the new namespace can not see parent process but the parent process namespace can see the child namespace. And the processes within new namespace now have 2 PIDs: one for new namespace and one for global namespace.

Linux kernel now tracks process’s PIDs using upid structure instead of a single pid value. The upid structure tells about the pid and the namespaces where that pid is valid.

struct upid {
	int nr;			/* moved from struct pid */
	struct pid_namespace *ns;	/* the namespace this value
						 * is visible in
						 */
	...
    };
    struct pid {
	atomic_t count;
	struct hlist_head tasks[PIDTYPE_MAX];
	struct rcu_head rcu;
	int level;		/* the number of upids */
	struct upid numbers[0];
    };

### Six namespaces

Inter process communication (IPC)
mount (mnt)
Network (net)
Process (pid)
User ID (user)
UTS 