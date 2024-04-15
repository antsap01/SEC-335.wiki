## Finding the vulnerability using metasploit

First steps to this lab is to find the open ports that are available on the server (10.0.5.28). Once this is done, you'll see that the server is a http server and eventually will find a phpmyadmin server on it. Find the version number for phpmyadmin and look it up on exploitdb (the version number is 4.8.1)

Once this is done, go to exploitdb and lookup the version number for phpmyadmin in exploitdb. Youll find two numbers, one is associated with EDB-ID and the other CVE. Focus on the CVE number. 

Since we are using metasploit to compromise Nancurinir, we will be looking inside the Metasploit modules for any phpmyadmin exploits. To do this run a command that looks like this: 

![image](https://github.com/antsap01/SEC-335/assets/113813026/1089d657-89bd-479b-b21b-b87cb581c8a1)

After this, look inside each file for a CVE number and try to find one that matches the number that was on exploitdb. 

The correct result will look like this: 

![image](https://github.com/antsap01/SEC-335/assets/113813026/ad6fd442-e3fc-472a-bd74-24e8086d565e)

## Using metasploit to exploit Nancurinir

Run _msfconsole_ to open metasploit

![image](https://github.com/antsap01/SEC-335/assets/113813026/e0516fed-59cc-4dcc-917a-7d0ebaca91b3)

Then run this command to use the exploit: 

![image](https://github.com/antsap01/SEC-335/assets/113813026/de080d85-177e-447d-b37d-92d21d784a5f)


