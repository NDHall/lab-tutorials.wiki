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

![name your ssh key](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/name_your_key.png) 

4. Save your ssh key to the folder you decided on earlier. As part of security on AWS, the private ssh key can only be downloaded once. So be sure you note where you have saved. Also, make sure the downloaded file ends in `.pem`.
![download your key](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/download_ssh_key.png)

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



