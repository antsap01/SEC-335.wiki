## Finding the vulnerability using Metasploit

First steps to this lab is to find the open ports that are available on the server (10.0.5.28). Once this is done, you'll see that the server is a http server and eventually will find a phpmyadmin server on it. Find the version number for phpmyadmin and look it up on exploitdb (the version number is 4.8.1)

Once this is done, go to exploitdb and lookup the version number for phpmyadmin in exploitdb. Youll find two numbers, one is associated with EDB-ID and the other CVE. Focus on the CVE number. 

Since we are using metasploit to compromise Nancurinir, we will be looking inside the Metasploit modules for any phpmyadmin exploits. To do this run a command that looks like this: 

![image](https://github.com/antsap01/SEC-335/assets/113813026/1089d657-89bd-479b-b21b-b87cb581c8a1)

After this, look inside each file for a CVE number and try to find one that matches the number that was on exploitdb. 

The correct result will look like this: 

![image](https://github.com/antsap01/SEC-335/assets/113813026/ad6fd442-e3fc-472a-bd74-24e8086d565e)

## Using Metasploit to exploit Nancurinir

Run _msfconsole_ to open Metasploit

![image](https://github.com/antsap01/SEC-335/assets/113813026/e0516fed-59cc-4dcc-917a-7d0ebaca91b3)

Then run this command to use the exploit: 

![image](https://github.com/antsap01/SEC-335/assets/113813026/de080d85-177e-447d-b37d-92d21d784a5f)

Once this command is successfully, run _options_ to see the options for the exploit

![image](https://github.com/antsap01/SEC-335/assets/113813026/e616239f-19c9-486b-9f40-a96c70d0f34f)

Now we have to change some options so this exploit works, to do this run these commands 

![image](https://github.com/antsap01/SEC-335/assets/113813026/c0d25144-3e4b-410f-aecc-2c08a8e8c088)

Once the new options are set, run _exploit_

If successful, the output will look like this 

![image](https://github.com/antsap01/SEC-335/assets/113813026/193c32be-dd42-4ccb-9402-c8c4ca570185)

Now enter the session number that was just opened, do this by running the following command: 

![image](https://github.com/antsap01/SEC-335/assets/113813026/056ac668-ac3d-4e11-8a6e-fec9cdd5678c)

You can now run getuid and it should show www-data

Run _shell_ and then run _python3 -c 'import pty; pty.spawn("/bin/bash")'_ to get a more sophisticated shell. Once this is run, you have gained compromise inside the machine. Now you can find the user-flag and root-flag 

![image](https://github.com/antsap01/SEC-335/assets/113813026/dffe972e-4997-4cb0-bddb-c2401d55770b)

Reflection: Comparing the two methods of exploitation, handcrafted exploits and Metasploit exploits, I found it way easier and more straight forward using the metasploit exploits rather than using the handcrafted exploits. However; finding the vulnerability and achieving a foothold were both the same because I would have to find the root password the same way either way. Also, in the end, the end results are always the same. Learning how to use metasploit was very useful and helped me understand the exploitation process a bit more because it it more straight forward than a handcrafted exploit


