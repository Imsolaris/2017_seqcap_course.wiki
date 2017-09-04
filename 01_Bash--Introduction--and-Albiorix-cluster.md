**_Bashing It All_**

![Bash...ing](https://www.shareicon.net/data/128x128/2016/06/19/603891_prog_512x512.png)

**Note:** If you are working on win environment, you will need a bash shell, such as: [MobaXtrem](http://mobaxterm.mobatek.net) or [Cygwin](https://www.cygwin.com)

**_Bash Basic cookbook_**

Check full path to working directory

`pwd`

**Make a directory**

`mkdir`

**list of directories and files**

`ls` - list all names of files and directories in working directory.

`ls -a` - list all names of files and directories in working directory, including hidden files.

`ls -l` the flag `-l` gives the names and more information, such as: types of file; permissions; number of hard links;  size; or last-modified date and filename.

**Entering and leaving folders**

`cd directory_true_path` - Entering

`cd directory_relative_path` - also Entering

`cd ..` - leaving the directory for the directory contaning the previous directory  

**Removing file or directory**

`rm file_a` - removes file_a

`rm -r directory1` - removes the directory1, note that the flag "recursively"  `-r` allows to remove directories

**creating file**

`touch my_file` - creates empty file named "my_file"

`echo hello world > my_file` - creates a file named "my_file" with "Hello world inside"

`"program_">  output_file` - creates a file names "output_file" with the output of the "program_a" instead of printing it on the command line
 
**changing names**

`mv file1 file2` - file1 is now called file2

`mv -r directory1 directory2` - Directory1 is now called Directory2

`mv file1 directory1` - moves file1 to directory1 

**copy/moving files**

`cp file1 full_path_directory1` - copies "file1" to "directory1"

`cp* full_path_directory1` - copies all files (`*`) from working directory to "directory1"

`cp -r * full_path_directory1` - copies all files (`*`) and Directories (`-r`) from working directory to "directory1"

_Bash scripts_

Bash is a language, therefore it is possible to creat scripts, in a text file to run the commands, instead of write it directly on the command line. This allows one to save the scripts as documentations of a certain analysis. 
The script as the following structure 

`#!/bin/bash`

`#This will be read as comment and not as command`

`echo hello world'

and to run the script, simply do `bash script_name.sh` or ` script_name.sh` in the command line 

_Other tutorials/courses_

https://ryanstutorials.net/bash-scripting-tutorial/
http://www.tldp.org/LDP/Bash-Beginners-Guide/html/
http://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO.html
http://www.bash.academy


**_Alborix cluster_**

_Manual Alborix_