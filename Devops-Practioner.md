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



