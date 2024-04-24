## Booting Kali from windows commands: 

First download a WinVM and a Kali ISO. In the VM settings for the windows vm, attach the Kali Linux ISO to the windows CD/DVD and check the Connected box

![image](https://github.com/antsap01/SEC-335/assets/113813026/6998a11b-a7ac-4726-b8d6-d5f4ad50010d)

After this is done launch and restart your windows VM box, while restarting press the f2 a bunch of times to get to the BIOS settings. From here move the CD-ROM Drive option to the top of the order:

![image](https://github.com/antsap01/SEC-335/assets/113813026/24d50303-7247-4b75-8262-d240dcbeb416)

This will launch the Kali VM inside the windows VM. 

Once in the Kali box run the command below

**Command to list all disks in kali**

![image](https://github.com/antsap01/SEC-335/assets/113813026/e06a3d00-4228-4781-864d-bb8f5adb92d3)

**Mounting windows disk to a directory**

![image](https://github.com/antsap01/SEC-335/assets/113813026/d3ccc70c-3607-4c52-9022-67e8ceb51fc7)


**moving cmd.exe to util**

To do this, first copy or move Utilman.exe into another file so that it doesn't get deleted during the next step. 

Do this by running **mv Utilman.exe _new file name_**

after this is done, copy the cmd.exe file into utilman.exe. Do this by using **cp cmd.exe utilman.exe**

Once this is done, detach the Kali ISO from the windows vm and then launch the windows vm as normal 

After this is done, you should be able to open up an administrative command line at the login screen by using CTRL + U or pressing the Ease of Access button. This should pop up

![image](https://github.com/antsap01/SEC-335/assets/113813026/c213e055-13d0-4652-9029-d3d78afdde30)


**Adding user to windows**

![image](https://github.com/antsap01/SEC-335/assets/113813026/e247e83d-6451-45bb-9ac8-6fa2be2d3573)

![image](https://github.com/antsap01/SEC-335/assets/113813026/f9a19fba-6193-4665-b467-e102ede23767)

Reflection: 

This lab was helpful in understanding how physical access works, though I know this is usually done with physical computers rather than VM. Seeing that you can Boot a Kali box from the windows OS and move .exe files to other location to gain administrative privilege's was interesting because it made gaining initial compromise to the machine easier. I was able to create a user and add them into the administrative group after moving the cmd.exe file to the utilman.exe file. This lab was straight forward as well as it wasn't hard to grasp the content of the lab
