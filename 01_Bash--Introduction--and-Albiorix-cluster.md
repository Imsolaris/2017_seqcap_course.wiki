**_What is BASH_**

![Bash...ing](https://www.shareicon.net/data/128x128/2016/06/19/603891_prog_512x512.png)

**_BASH Basic cookbook_**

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

**Removing file or directory **

`rm file_a` - removes file_a

`rm -r directory1` - removes the directory1, note that the flag "recursively"  `-r` allows to remove directories

**creating file **

`touch my_file` - creates empty file named "my_file"

`echo hello world > my_file` - creates a file named "my_file" with "Hello world inside"

`"program_">  output_file` - creates a file names "output_file" with the output of the "program_a" instead of printing it on the command line
 
**changing names **

`mv file1 file2` - file1 is now called file2

`mv -r directory1 directory2` - Directory1 is now called Directory2

`mv file1 directory1` - moves file1 to directory1 

**copy/moving files**

`cp full_path_directory1`

_BASH scripts_

_Other tutorials/courses_

_Links for questions (not just BASH)_

**_Command line_**

_Bash shell for win (e.g.):_ [MobaXtrem](http://mobaxterm.mobatek.net) or [Cygwin](https://www.cygwin.com)

**_Alborix cluster_**

_Manual Alborix_