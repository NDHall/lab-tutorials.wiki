# Preparation

1. Make sure you have a terminal open and in the directory you plan to save your SSH key for the conference. If you need instructions on how to do that visit (this helpful.lin.com). 

2. Have your username and password ready.


3. Go to [www.iwgctraining.com](https://www.iwgctraining.com) and login.

4. Once your are logged in you will see the dashboard.

# Generate SSH Key 

1. Select the `SSH Keys` button on the vertical ribbon. 

![dashboard](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/ssh_key_dashboard.png)

2. Click `Create Key` button in the upper right corner of the screen.
![https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/create_key_button.png](create key))

3. Pick a descriptive name, give your future self a hint about the function of the key and hit `Create Key` button. 

![name your ssh key](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/key_create_training_spcheck.png) 

4. Save your ssh key to the folder you decided on earlier. As part of security on AWS, the private ssh key can only be downloaded once. So be sure you note where you have saved. Also, make sure the downloaded file ends in `.pem`.
![download your key](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/download_ssh_key.png)

5. Now in terminal make the downloaded key private by typing

```
chmod 600 "your file name here.pem"
```

# Load Study

All studies will load in a similar manner. For this example we are going to use the Command Line 101 module. If you are enrolled in a different course, the process will be similar. 

1. Click on `Studies` 

![studies](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/studies_dashboard.png)

2. Click on `Organization`.

![organization](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/studies_organization.png)

3. Select the data appropriate to your module. In this case it is Command Line 101.

![select data](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/studies_select_data.png)

4. Select the LinuxWorkspace image.

![select compute type](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/studies_select_compute_01.png)

5. Select `Next`

![select next](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/studies_select_compute_02.png)

6. Fill in the Create Workspace form. 

![hits on workspace configuration](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/studies_create_workspace.png)

7. AWS will now build an instance for you to use. This will take some time. Expect to wait about 5 minutes.

![Waiting](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/workspace_pending.png) 

# Connecting Using SSH

1. When the machine is ready it will be marked `available`

![available](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/workspace_02_ready.png)

2. Click on `Connections` button.

![connect](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/workspace_03_connections.png)

3. Make sure SSH Key is the one you made earlier and then click `Use this SSH Key`. As soon as you click that button a clock will start, but don't panic you have plenty of time. 

![select your key](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/workspace_select_key.png)

4. Copy the example command with the copy button. Then paste the command into your terminal and hit enter.

![copy the command](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/workspace_06_copy_command.png)

5. If you have succeeded you will see a message similar to this.

```
obscureLiteraryCharacter@WittyComputerName iwgc_ssh_keys % ssh -i 'iwgc2021training01.pem' ec2-user@ec-somestringofnumbers-0.compute-1.amazonaws.com
The authenticity of host 'ec2-user@ec-somestringofnumbers-0.compute-1.amazonaws.com (another.numeric.string)' can't be established.
ECDSA key fingerprint is SHA256:yx56youProbablyDontNeedToReadThisPartHexaSomething8x.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```
Enter `yes` it is okay.

6. Then you will see this

```
Last login: Tue Sep 14 15:12:18 2021 from some.ip.address

       __|  __|_  )
       _|  (     /   Amazon Linux 2 AMI
      ___|\___|___|

https://aws.amazon.com/amazon-linux-2/
Mounting internal study "module01" at "/home/ec2-user/studies/module01"
(base) [ec2-user@ipsomeOtherIpAddress ~]$
```


If you get an error message like the one below, it means that you need to `chmod 600` your `.pem` file.


```
Failed to add the host to the list of known hosts (/Users/obscureLiteraryCharacter/.ssh/known_hosts).
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0644 for 'iwgc2021training01.pem' are too open.
It is required that your private key files are NOT accessible by others.
This private key will be ignored.
Load key "iwgc2021training01.pem": bad permissions
ec2-user@ec-someIpAddress.compute-1.amazonaws.com: Permission denied (publickey,gssapi-keyex,gssapi-with-mic).
```









