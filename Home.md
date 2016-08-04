#Let us Learn Systemd

### 1. What is systemd?

The **systemd** is the new system and service manager in Linux mainly from Fedora 18 and now adopted by many major Linux distro. The Systemd replaces the Upstart init daemon while providing backward compatibility for legacy System V ( Run Control scripts - RC ) service scripts. 

The "systemd" offers the following benefits over init:

* Services are started in parallel wherever possible using socket-based activation and D-Bus.

* Daemons can be started on demand.

* Processes are tracked using control groups (cgroups).

* Snapshotting of the system state and restoration of the system state from a snapshot is supported.

* Mount points can be configured as systemd targets.

The "**systemd**" is the first process that starts after the system boots, and is the final process that is running when the system shuts down. systemd controls the final stages of booting and prepares the system for use. systemd also speeds up booting by loading services concurrently.





![SystemD Components](https://github.com/gurucp/Systemd/blob/master/Systemd-components.png)






###1.1 Linux Boot Process

When a Linux system boots, it performs the following operations:

 1. The computer's BIOS performs a power-on self-test (POST), and then locates and initializes any peripheral devices including the hard disk.

 2. The BIOS reads the Master Boot Record (MBR) into memory from the boot device. The MBR stores information about the organization of partitions on that device.
    On a computer with x86 architecture, the MBR occupies the first 512 bytes of the boot device. The first 446 bytes contain boot code that points to the boot
    loader program, which can be on the same device or on another device. The next 64 bytes contain the partition table. The final two bytes are the boot signature,
    which is used for error detection (MBR = 512 Bytes. 446 (Boot code) + 64 (Partition Table) + 2 (Signature)= 512.

 3. The default boot loader program used on most of the Linux is GRUB 2, which stands for GRand Unified Bootloader version 2. The boot loader loads the
    vmlinuz kernel image file into memory and extracts the contents of the initramfs image file into a temporary, memory-based file system (tmpfs).

 4. The kernel loads the driver modules from the initramfs file system that are needed to access the root file system.

 5. The kernel starts the systemd process with a process ID of 1 (PID 1). systemd is the ancestor of all processes on a system. systemd reads its configuration
    from files in the /etc/systemd directory. The /etc/systemd/system.conf file controls how systemd handles system initialization.

    Example:
             [root@gcpadman-laptop ~]# ps 1
              PID TTY      STAT   TIME COMMAND
    1 ?        Ss     0:02 /usr/lib/systemd/systemd --switched-root --system --deserialize 24


 6. systemd reads the file linked by /etc/systemd/system/default.target, for example /usr/lib/systemd/system/multi-user.target, to determine the default system target.
    The system target file defines the services that systemd starts. systemd brings the system to the state defined by the system target, performing system 
    initialization tasks such as:


 Example:

             

           root@gcpadman-laptop ~]# ls -l /etc/systemd/system/default.target 
           lrwxrwxrwx. 1 root root 36 Jul 25 12:24 /etc/systemd/system/default.target -> /lib/systemd/system/graphical.target
                



    * Setting the host name.

    * Initializing the network.

    * Initializing SELinux based on its configuration.

    * Printing a welcome banner.

    * Initializing the system hardware based on kernel boot arguments.

    * Mounting the file systems, including virtual file systems such as the /proc file system.

    * Cleaning up directories in /var.

    * Starting swapping.
