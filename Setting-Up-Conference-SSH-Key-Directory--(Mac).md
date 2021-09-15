# Set Up the Terminal

If you are using a Mac Operating System you will have access to a terminal. Start by opening your terminal program. Look in Applications >> Utilities

![mac terminal location in finder](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/mac_terminal_location.png)


* Open the Terminal app 

* Make sure you are in your home directory type in `cd` and hit return.

* You are now going to create a directory to store the ssh keys for and from this conference. These keys allow your computer to access the remote resources provides by Amazon Web Services, AWS. Since these resources are ephemeral, it will be better to keep them separate from your more durable ssh keys. 

* The command below will move your terminal to your home directory. Check if the directory `iwgc_ssh_keys` exists if it does not, then it makes the directory and moves into the directory.
```
cd ${HOME}; if [ ! -d iwgc_ssh_keys ]; then mkdir iwgc_ssh_keys ; fi && cd iwgc_ssh_keys
```

You can move this somewhere else like Desktop, Downloads etc ... if you would like.

# Connect to Service Work Bench
You are now ready to load your first instance follow this [link](https://github.com/NDHall/lab-tutorials/wiki/Loading-Your-First-Instance)to 
 continue.



