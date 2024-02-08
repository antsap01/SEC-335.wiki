## Lines of code used in this lab 

![image](https://github.com/antsap01/SEC-335/assets/113813026/9cf96f99-c5d3-445a-b87a-3697c5c5f47b)

This nmap scan is performing a nmap scan on the network address 10.0.5.0/24 and the switches allowed the output to only output the IP address that responded to the DNS lookup queries. 

![image](https://github.com/antsap01/SEC-335/assets/113813026/725c43e4-aea5-4c10-98d2-e6cbe5934e62)

This line of commands takes the output of the file, the output of the last command, and parses it in order to extract the IP address that responded to the DNS lookups 

![image](https://github.com/antsap01/SEC-335/assets/113813026/cd98e370-6887-4cf0-b77c-af79d2670bb6)

This nmap scan is performing an nslookup on a range of IP addresses, the DNS server is 10.0.5.22 as indicated in the switch. The command is run and the awk command allows to output to only print the 5 and 6th line of the original output. The grep is looking for any responsive servers by searching for the common domain name that is associated with responsive IP addresses. 

![image](https://github.com/antsap01/SEC-335/assets/113813026/f582b3bd-2020-4253-ac58-204a29f77b21)

This line of commands takes a file and parses it to extract only IP addresses from the file as well as their associated domain name. 

Source code


Reflection:

This lab was a little bit difficult only because some of the deliverables required commands that were long so which made me go back and learn some old knowledge that I've forgotten in past classes. However; it is a good thing because I was able to refresh my memory on some of the basic commands and relearn how they work. Such as AWK, nmap (and it's swithces), and relearning how to properly parse a file to get a certain output 