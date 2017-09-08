# **Bashing It All**

![Bash...ing](https://www.shareicon.net/data/128x128/2016/06/19/603891_prog_512x512.png)

**Note:** If you are working in win environment, you will need to install a bash shell, such as: [MobaXtrem](http://mobaxterm.mobatek.net) or [Cygwin](https://www.cygwin.com)

## **Bash Basic cookbook**

Check full path to working directory

`pwd`

### **Make a directory**

`mkdir`

### **list of directories and files**

`ls` - list all names of files and directories in working directory.

`ls -a` - list all names of files and directories in working directory, including hidden files.

`ls -l` the flag `-l` gives the names and more information, such as: types of file; permissions; number of hard links;  size; or last-modified date and filename.

### **Entering and leaving folders**

`cd directory_true_path` - entering

`cd directory_relative_path` - also entering

`cd ..` - leaving the directory for the directory contaning the previous directory  

### **Removing file or directory**

`rm file_a` - removes file_a

`rm -r directory1` - removes the directory1, note that the flag "recursively"  `-r` allows to remove directories

### **creating file**

`touch my_file` - creates empty file named "my_file"

`echo hello world > my_file` - creates a file named "my_file" with "Hello world inside"

`"program_">  output_file` - creates a file names "output_file" with the output of the "program_a" instead of printing it on the command line

`vi file1`- opens the "file1" and by typing "I" one can change the file (insert mode), ´esc´ to lead insert mode. To leave and save type `wq`


`nano file1` - opens the "file1" and allow editing. to quit press `q`

`less file1`  - allows to look at file1, even if compressed
 
### **changing names**

`mv file1 file2` - file1 is now called file2

`mv -r directory1 directory2` - Directory1 is now called Directory2

`mv file1 directory1` - moves file1 to directory1 

### **copy/moving files**

`cp file1 full_path_directory1` - copies "file1" to "directory1"

`cp* full_path_directory1` - copies all files (`*`) from working directory to "directory1"

`cp -r * full_path_directory1` - copies all files (`*`) and Directories (`-r`) from working directory to "directory1"

### **Bash scripts**

Bash is a language, therefore it is possible to creat scripts, in a text file to run the commands, instead of write it directly on the command line. This allows one to save the scripts as documentations of a certain analysis. 
The script as the following structure 

`#!/bin/bash`

`#This will be read as comment and not as command`

`echo hello world`

and to run the script, simply do `bash script_name.sh` or ` script_name.sh` in the command line 

## **Other tutorials/courses for Bash**

https://ryanstutorials.net/bash-scripting-tutorial/

http://www.tldp.org/LDP/Bash-Beginners-Guide/html/

http://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO.html

http://www.bash.academy

# **Albiorix cluster**

Albiorix cluster was created in 2007 by Gothenburg University, Department of Plant and Environmental Sciences (now BioEnv).
Despite the some specificity of this cluster, and to be restricted to whom works or studies at Gothenburg University, there are some things that it has in common with other clusters, namely: 

Login with the command `ssh`: `ssh User_name@albiorix.bioenv.gu.se`

copy files with `scp` command: `scp -r stud*XX*@albiorix.bioenv.gu.se:/home/stud*XX*/directory1 .` - copies a file or directory from the cluster to the computer

`scp -r directory1 stud*XX*@albiorix.bioenv.gu.se:/home/stud*XX*`- copies the "directory1" from the computer to the cluster

An alternative to up and download files/directories is to use a graphical interface software to connect servers, such as: [Cyberduck](https://cyberduck.io/?l=en)

## **Screen**

Screen allows one to start an analysis, and to close the computer you are using and leaving the analysis running without being logged in. 

`screen` - start a screen, and it is nice if you only will run one analysis 

For multiple analysis it is nice to have several screens, with relatable names, and that is done by - `screen -S screen_name`

To detach the screen use ´CTRL+A+B

`screen -r name_screen` - To re-attach the screen use 

`CTRL + D` - to kill a screen

But sometimes the command above will not work to kill the screen, so one should try

`screen -S screen1 -X quit` - to kill "screen1"

`screen -S * -X quit` - to kill all screens

`screen -ls` - gives all screen existent and if you are attached to a screen or not 

## **login to the computer node high mem**

The high_memm consists of one compute node, but has 64 CPU cores and 512Gb of RAM. 2Tb of disk space is available. This queue is suitable for analyses that requires many CPU cores and lots of memory. One can run jobs up to 9 hours without queue!

`$ qlogin -q high_mem` - And request 9 hours by typing "9"


## **More about Albiorix**

[_Manual for Albiorix_](http://albiorix.bioenv.gu.se/web/site/manual.html)

[_Albiorix Tutorials_](https://github.com/The-Bioinformatics-Group/Albiorix/wiki/Tutorials)