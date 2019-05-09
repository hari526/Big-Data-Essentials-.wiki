Welcome to the Big-Data-Essentials- wiki!
* HDFS
* Map reduce - batch processing pipelines, in memory computations
* File system exploration - Store data, control data, retrieve data.
 Uses: store data into named files, hierarchy of files, structure and logic rules to manage files.
 Explore: ex: gnome's, windows explorer, finder.
 Bash: command interpreter, programming language, actions, can read and execute commands from a file which is script.
 Bash commands for system exploration: 
ls : list contents of directory, 
ls -l : long listing format
ls -lh : human readable format
ls -lSh : sort by size and by the exist time
ls directoryname : ex: ls conda
cd : change directory
pwd : present working directory
du : space used by files
df : disk space available
man : manual help ex : man pwd
* File system managing : 
mkdir , cp , mv rename or move, rm , touch : update file timestamps or create empty file
* File content exploration 1 : 
cat : display contents of file
head : list top items
tail : list last items, allows scrolling
more : output display more items
less : output display less items
wc : word count of lines, words and bytes for each line
grep : "global regular expression print" find lines with keyword or pattern
* File content exploration 2:
modify text files:
vim : text editor esc :wq!
cut : drop sections of each line of file/files
 ex : cut -d -f 
tr : translates one set of characters to another ex: tr -d
sort : sorts contents of text file ex: sort -r -k -n 
awk : programming language for text editing
special symbols : > overwrites file if exists or creates new file if does not exist
>> appends to the file
| pipe output of first as input to the next
EX:
* substitute all the commas ‘,’ to spaces ‘ ’ in a file? - cat input.txt | tr ',' ' '
* first 5 columns of a file and write them into another file? - cut -d ' ' -f5 input.txt > output.txt

* Processes:
free : displays total amount of free and used memory ex: free -g print giga bytes
top : provides dynamic real time view of running system
ps : provides snapshot of currently running processes ex: ps -a
kill : terminal or sends a signal to a process
ex: ps and find process id - now kill -9 process id.
ps command and check if the same process exists or not.
nice: runs a command with a modified scheduling priority.
