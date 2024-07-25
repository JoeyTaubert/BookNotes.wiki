# Chapter 1 - Getting Started with the Basics

## Linux Filesystem
Linux uses a logical filesystem. The top of the file structure is /, which is referred to as the "root" of the filesystem. Important subdirectories are as follows" 
<br>`/root` - The home directory of the "root" user
<br>`/etc` - Generally contains the Linux config files, files that control when and how programs start up
<br>`/home` - User's home directories
<br>`/mnt` - Where other filesystems are attached or mounted to the filesystem
<br>`/media` - Where CDs and USBs are usually attached or mounted to the filesystem
<br>`/bin` - Where application binaries (executables) reside
<br>`/lib` - Where libraries reside, these are shared programs that are similar to DLLs in windows

And others include:
<br>`/boot` - Kernel image
<br>`/proc` - View of internal kernel data
<br>`/sys` - Kernel's view of the hardware
<br>`/dev` - Special device files
<br>`/sbin` - Binaries that require administrative privilege
<br>`/usr` - Contains its own /bin, /sbin, and /lib folders specific to a user

## Basic Linux Navigation
Will not be discussed whatsoever

## Finding Stuff
* `locate` (keyword) - Prints paths to files containing the keyword in the name
* `whereis` (binary) - Prints the location of a desired binary
* `which` (binary) - Prints the PATH variable only of the specified binary
* `find` (directory to look under) (options) (expression/keyword) - A very powerful searching utility
* `grep` - filters output based on keywords

## Other Commands
* `ps aux` - Shows running processes