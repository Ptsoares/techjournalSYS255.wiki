# Lab Summary

# Useful Commands and Instructions
Note helpful commands located in the "Tech Journal Questions" section.
`man` shows you the documentation for commands.
`q` is how to exit out of the documentation.
The "Down Arrow" key is used to scroll through documentation.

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
