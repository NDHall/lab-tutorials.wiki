# Motivation

As Biologists it is common to come across a published genome, and even some functional analysis. Here I outline how command line tools 
`egrep`, `awk`, `cut`, and `samtools` can help you generate a list of proteins based on the output of functional annotation program `iprscan`.

During this walk through you will also learn how, how to access an EC2 instance using AWS service workbench, and navigate the file structure.


# Accessing Service Workbench.

1. Login to your account.
2. Create an SSH key.
3. Download the SSH key to a secure directory.
3. `chmod 600  <SSH key>`  If this is not done, AWS will reject your key because it is not secure.
4. Click the connection button.
5. Choose the machine to which you will connect.
6. Click the connection button.
7. Copy the link connect. 
8. Make sure you are in the same directory as your SSH key and paste the link into your terminal window.


# Navigating the EC2 Instance

Let's start by looking around.
```
(base) [ec2-user@ip-10-0-7-145 ~]$ pwd
/home/ec2-user
```
Notice first the command prompt has a section called `(base)` this tells us that `conda` is installed and activated. `conda` is a very useful way to manage program installation, particularly for bioinformatics software. We don't have time to work through `conda` here but keep it in mind as you attack new projects in the future. 

Next, the prompt gives us our username `ec2-user` and the machine name `ip-10-0-7-145`

Finally I entered `pwd` which stands for _print working directory_ and the diretory we are in is `/home/ec2-user`



For this tutorial we will be using public data mounted to our instance as part of a storage device called and S3 bucket this is happening behind the scenes. The important detail is that you can not read or write into the s3 bucket as it is currently configures. 





