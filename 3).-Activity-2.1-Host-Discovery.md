## Creating a script to ping a certain IP range 

Create a script that is similar to ping a certain IP range

![image](https://github.com/antsap01/SEC-335/assets/113813026/379fda90-cc1d-4b41-bebc-f3e7771aa6df)

Run _bash ping.bash >> sweep.txt_ to append the output to a text file. 

## Doing the same thing but with fping 

Create a script similar to this one to ping a range of IP address and output only the IP addresses that are responding to the ping

![image](https://github.com/antsap01/SEC-335/assets/113813026/0ba467d0-6294-4ab4-a09a-0176677b783b)

## Doing this with nmap 

Create a script similar to this one to ping a range of IP address and output only the IP addresses that are up

![image](https://github.com/antsap01/SEC-335/assets/113813026/105daebf-b4d1-43fd-91c7-71f95326fa89)


One issue I ran into the most was figuring out that I had to use only the -sn option for nmap to get the IP addresses that were up rather than using -v -n which is what I was using before. this gave me a list of all the IPs, both up and down. 
