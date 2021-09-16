# In Progress

# Download MobaXterm

In my experience MobaXterm is a very nice terminal emulator. The `Home Edition` will be sufficient for our needs. I strongly suggest using MobaXterm even if you are already running Windows subsystem linux on your machine, because it will make it easier to trouble shoot during the sessions.

[link to download MobaXterm](https://mobaxterm.mobatek.net/download.html)

Video[(MobaXterm Install Example From NC State)](https://youtu.be/ycUBjqyjORE?t=165)

# Configure MobaXterm

This video [(MobaXterm Set Home Example From NC State)](https://youtu.be/ycUBjqyjORE?t=165) demonstrates how to change your home directory in MobaXterm. I suggest using `IWGC_Conf` or something that is informative to you instead of `HPC`. When making your directory name, it is best to avoid adding spaces since these have to be escaped in the command line environment. For example, if you made a directory called `IWGC Conf` to access it on the terminal you would have to type in `IWGC\ Conf` or `"IWGC Conf"` instead of `IWGC_Conf`.

# Create IWGC_Keys Directory

Once you know where you are satisfied with your MobaXterm home directory configuration we can set up a the keys directory

* You are now going to create a directory to store the ssh keys for and from this conference. These keys allow your computer to access the remote resources provides by Amazon Web Services, AWS. Since these resources are ephemeral, it will be better to keep them separate from your more durable ssh keys, if you have any.

* The command below will move your terminal to your home directory. Check if the directory iwgc_ssh_keys exists if it does not, then it makes the directory and moves into the directory.

```
cd ${HOME} ; if [ ! -d iwgc_ssh_keys ]; then mkdir iwgc_ssh_keys ; fi && cd iwgc_ssh_keys

```

# Connect to Service Work Bench
You are now ready to load your first instance follow this [link](https://github.com/NDHall/lab-tutorials/wiki/Loading-Your-First-Instance)to 
 continue.
