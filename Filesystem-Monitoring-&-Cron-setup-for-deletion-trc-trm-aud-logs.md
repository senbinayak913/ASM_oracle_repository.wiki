# Linux Distributions

A Linux distribution (distro) is a collection of software built on the Linux kernel, including system tools, applications, and package management, designed to provide a complete operating system with a consistent interface and easy software installation.

## Popular distributions:

**Red Hat Enterprise Linux (RHEL)**: Enterprise Linux developed by Red Hat, known for stability and long-term support.

**Fedora**: Community-driven distro sponsored by Red Hat with newer features and faster updates.

**Ubuntu**: Developed by Canonical, popular for desktop and server use, easy for beginners.

**Debian**: Community-developed, highly stable distribution with three branches: stable, testing, and unstable.

### Working with Directories in Linux

### These commands help navigate and manage directories in Linux.

### Check current directory

### pwd → Shows the present working directory.

### ## Change directory

### cd /etc → Move to the /etc directory.

### cd → Go to your home directory.

### cd /boot/grub → Move to /boot/grub.

### cd .. → Move to the parent directory.

### cd / → Go to the root directory.

### List directory contents

### ls → List files in current directory.

### ls -l → Long listing with permissions, size, owner.

### ls /etc → List files inside /etc while staying in current directory.

### ls /bin /sbin → List files in both directories.

### ls ~ → List files in the home directory.

### List hidden and detailed files

### ls -al ~ → Shows all files including hidden ones in home directory.

### Human-readable file sizes

### ls -lh /boot → Shows file sizes in KB/MB/GB format.

### Create a directory

### mkdir ~/testdir → Creates a folder named testdir in the home directory.

### Linux File System

### The root directory / is the top of the Linux file tree, and all other directories (like /etc, /boot, /home) branch from it.


## Binary directories

Binaries are files that contain compiled source code (or machine code). Binaries can be executed on the computer. Sometimes binaries are called executables.

### /bin
### The /bin directory contains binaries for use by all users. According to the FHS the /bin directory should contain /bin/cat and /bin/date (among others).
### ls /bin

<img width="407" height="597" alt="image" src="https://github.com/user-attachments/assets/6a637c7c-bb48-44f8-8fe4-65fc9ad01c1c" />

### /lib

### Binaries found in /bin and /sbin often use shared libraries located in /lib. Below is a screenshot of the partial contents of /lib.

<img width="620" height="276" alt="image" src="https://github.com/user-attachments/assets/d53abe11-e048-426b-9e7b-2ebf1cf59463" />

/opt

### The purpose of /opt is to store optional software. In many cases this is software from outside the distribution repository. You may find an empty /opt directory on many systems. A large package can install all its files in /bin, /lib, /etc subdirectories within /opt/ $packagename/. If for example the package is called wp, then it installs in /opt/wp, putting binaries in /opt/wp/bin and manpages in /opt/wp/man

<img width="386" height="41" alt="image" src="https://github.com/user-attachments/assets/e074ec07-ea68-4de7-babd-fd812422705d" />


## Configuration directories
/boot

### The /boot directory contains all files needed to boot the computer. These files don't change very often. On Linux systems you typically find the /boot/grub directory here. /boot/grub contains /boot/grub/grub.cfg (older systems may still have /boot/grub/grub.conf) which defines the boot menu that is displayed before the kernel starts.
<img width="551" height="278" alt="image" src="https://github.com/user-attachments/assets/2b7c386d-9412-494e-8a06-d454faeabb1c" />

### /etc

### All of the machine-specific configuration files should be located in /etc. Historically /etc stood for etcetera, today people often use the Editable Text Configuration backronym.
### Many times the name of a configuration files is the same as the application, daemon, or protocol with .conf added as the extension

<img width="622" height="521" alt="image" src="https://github.com/user-attachments/assets/d83eb2f8-8fc7-4c69-8c98-c18e0f6ea074" />

## In memory directories
/dev
Device files in /dev appear to be ordinary files, but are not actually located on the hard disk.
The /dev directory is populated with files as the kernel is recognising hardware.

### common physical devices
### Common hardware such as hard disk devices are represented by device files in /dev. Below a screenshot of SATA device files on a laptop and then IDE attached drives on a desktop.
### (The detailed meaning of these devices will be discussed later.)

<img width="1745" height="221" alt="image" src="https://github.com/user-attachments/assets/693879c7-990d-4315-b38e-680ce16e74df" />

### /var variable data

### Files that are unpredictable in size, such as log, cache and spool files, should be located in /var.

### /var/log
### The /var/log directory serves as a central point to contain all log files.
<img width="587" height="501" alt="image" src="https://github.com/user-attachments/assets/3058bd55-144d-4b7d-a649-e514dc0daa50" />

### whoami
### The whoami command tells you your username.
<img width="318" height="38" alt="image" src="https://github.com/user-attachments/assets/122d1b8f-5728-4432-ac5e-055776ed12bc" />

### who
### The who command will give you information about who is logged on the system.

<img width="425" height="77" alt="image" src="https://github.com/user-attachments/assets/40c448d4-75f0-4bb1-bdac-9c95a9dbe314" />

### w
### The w command shows you who is logged on and what they are doing.
<img width="307" height="35" alt="image" src="https://github.com/user-attachments/assets/4e23ffea-a535-4547-98c0-976249e16d5d" />

### id
### The id command will give you your user id, primary group id, and a list of the groups that you belong to.
<img width="1856" height="51" alt="image" src="https://github.com/user-attachments/assets/9f042e49-338c-44e5-9d1f-0342a04b3f21" />









