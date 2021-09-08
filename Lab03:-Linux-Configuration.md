# Lab Summary
The goal of this lab is to setup and network the dhcp (Dynamic Host Configuration Protocol) using the nmtui application, in addition to setting up user accounts, the DNS configuration, and expose the user to navigating Linux.
# Useful Commands and Instructions
Note helpful commands located in the "Tech Journal Questions" section. 
* `man` shows you the documentation for commands. 
* `q` is how to exit out of the documentation. 
* The "Down Arrow" key is used to scroll through documentation. 
* "ctrl + u" is used to erase any password being entered into the command prompt so that you can start from scratch (since you can't see what is being entered when you type in a password). 
* `ssh parker@dhcp01-parker` is the command used to remotely access the dhcp VM from the workstation VM (requires dhcp account password)
* `cd /home` translated to "change directory to home"
* (review) `ls` lists the contents of a directory
* `~` is the shortcut to home in the terminal environment
* `sudo` elevates privileges (if you have administrative access and a password). This can be used for single commands by entering `sudo` before the command, or it can be used for an extended time with `sudo -i`. Remember to `exit` the root user shell, but be careful not to exit out of ssh too (if applicable).
* `ls ~` followed by `ls -la ~` will show you hidden files.
* "tab" will autofill commands.
# Problems and Troubleshooting
One of the sticking points that I came across was the question regarding how to clear the bash command history. Using `man history` provided an answer, however when applied and tested it proved unsuccessful. After discussing this with peers and the professor, it was decided that they would look further into the issue and continue forward focusing on the remainder of the tasks at hand.
# Tech Journal Questions
## 3 New Linux Commands:
### `df` 
type: df -h to see disk utilization (file system disk space usage). Take note of the Size, Used, Use% and Mount on columns.
This displayed (with -h in human readable format) the disk space usage in a series of columns what's been used, what's available, where the storage is mounted, etc.
### `free`
Displays the amount of free and used memory in the system (reference: `man free`). There are customization options available, such as viewing memory in bytes or kilobytes.
This displayed two rows, "Mem" and "Swap" with the columns labelled for the totals, what's been used, what's free, what's shared, what's in the cache, an what's available.
### `w`
Shows who is logged on and what they are doing (result of `man w`). This provides lots of useful information such as how long the system has been running and what the system load averages are (for the past few minutes).
### `touch`
This command creates a new file which can be edited through the CL. `touch` followed by the desired directory and name and format will allow you to create a new file in the specified directory under a specific file type. For example: `touch /home/parker/Documents/example.csv` would generate a .csv file under the name "example" in the documents directory.
### `locate -i` (non-case sensitive)
This command is used to locate a file with a given keyword (or keywords, if you separate the keywords with an "*"). Using `-i` makes the keyword non-case sensitive. 
### `grep`
The `grep` command is incredibly useful, as it is essentially "ctrl + f" for Linux. When inputted with a keyword, the given file will be searched for that keyword and the line with the keyword will be highlighted.
### [New Commands Reference](https://www.hostinger.com/tutorials/linux-commands)