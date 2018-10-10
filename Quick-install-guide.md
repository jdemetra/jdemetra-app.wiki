# Quick Install Guide

This guide provides basic installation instructions of **JDemetra+** for users.

## System requirements

JDemetra+ runs on operating systems that support the Java VM (Virtual Machine) such as:

* Microsoft **Windows**
* **Ubuntu**
* **Solaris** OS
* Macintosh **OS X** 

JDemetra+ should also run on the various other Linux distributions.

## Required software

JDemetra+ runs on the **Java SE Runtime Environment (JRE) version 8 or later**. You can download the JRE for your platform at [http://www.oracle.com/technetwork/java/javase/downloads](http://www.oracle.com/technetwork/java/javase/downloads).

## Installation instructions

1. Download the platform-independent zip package at:  
   [https://github.com/jdemetra/jdemetra-app/releases/latest](https://github.com/jdemetra/jdemetra-app/releases/latest)
2. Extract it to any folder on your system
3. Run the executable file located in the `nbdemetra/bin` directory:  
   Windows: `nbdemetra64.exe`  
   Linux, Solaris and Mac OS X: `$ ./nbdemetra`

### Java 9 specific instructions
To run JDemetra+ with Java 9, you need to add two options at launch:
1. the path to Java 9 binaries
2. the optional module that allows an XML engine (JAXB) to be available at runtime

This can be done by either
* editing the config file `nbdemetra/etc/nbdemetra.conf`  
  * `jdkhome="C:\path_to_java9"`  
  * `default_options="-J--add-modules=java.xml.bind`  
* adding some parameters to the command line  
   e.g. `nbdemetra64.exe --jdkhome "C:\path_to_java9" -J--add-modules=java.xml.bind`

## Config file

The **main config file** of JDemetra+ is located at `{demetra-install-dir}/etc/nbdemetra.conf`.  
It can be used to customize the launch parameters of the application such as:
- `*_userdir`: the user directory where logs, cache, plugins are stored
- `jdkhome`: the location of the Java runtime used to run JDemetra+ on
- `default_options`: any parameters passed to the Java runtime or JDemetra+ during startup such as memory configuration parameters, debugging options, fontsize, look and feel switches, ...
- `extra_clusters`: the paths to additional clusters separated by colons (Linux, Solaris, Mac OS X) or semicolons (Windows)

There is also a **user config file** that overrides the main file and is located at `{user-dir}/etc/nbdemetra.conf`.  
It is useful when a user needs a specific configuration or if the user has not the permission to modify the main config.

## Troubleshooting

If the launching of JDemetra+ fails, you can try the following operations:

1. **Check if Java SE** Runtime Environment (JRE) **is properly installed** by typing in the following command in a terminal: `java -version`
2. **Check the logs** in your home directory:  
   Windows: `%appdata%/.nbdemetra/dev/var/log/`  
   Linux and Solaris: `~/.nbdemetra/dev/var/log/`  
   Mac OS X: `~/Library/Application Support/.nbdemetra/dev/var/log/`
3. **Clear the cache** in your home directory by deleting the following folder:  
   Windows: `%appdata%/.nbdemetra/dev/var/cache/`  
   Linux and Solaris: `~/.nbdemetra/dev/var/cache/`  
   Mac OS X: `~/Library/Application Support/.nbdemetra/dev/var/cache/`

## A few tips

It is possible to customize the startup parameters of JDemetra+.  
These parameters can be set by adding an option on the command line or by editing the config file `nbdemetra/etc/nbdemetra.conf`.

* You can run JDemetra+ with a **specific JRE** (not system default) by either
  * editing the `jdkhome` property of the config file  
  * adding the parameter `--jdkhome` on the command line  
  e.g. `nbdemetra64.exe --jdkhome "C:\path_to_java"`
* You can use a **custom user directory** by either
  * editing the `default_userdir` property of the config file  
  * adding the parameter `--userdir` on the command line  
  e.g. `nbdemetra64.exe --userdir "C:\path_to_user_dir"`

