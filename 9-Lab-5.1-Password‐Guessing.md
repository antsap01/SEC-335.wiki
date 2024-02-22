## cewl 

you can use cewl to search the contents of a webpage. to use cewl use a syntax that looks like this: 

cewl http://(webaddress) 

example: 

![image](https://github.com/antsap01/SEC-335/assets/113813026/7469f725-7e98-460f-8a1b-7765efe90779)

the -d switch tells cewl to search the webpage down to 3 urls. without specifying the depth it will only to a depth of 2 (this is the default). 


## RSMANGLER

RSMANGLER syntax: 

![image](https://github.com/antsap01/SEC-335/assets/113813026/c034d255-5922-4838-b2a8-7535f034021a)

The -m and -x switches allows rsmangler password sizes to be between 9 and 12 characters. 

## dirb

DIRB is a web content scanner. looks for existing or hidden webojects. 

**Installing dirb/updating dirb**

_sudo apt update_

_sudo apt install dirb -y_

**using dirb** 

sytax for dirb: 

_dirb (website url) -options_

one option that was used is -r which turns of recursion. 

use _man dirb_ to learn more about dirb 

## Hydra, using it to bypass admin directory and find ssh passwords 

**bypass authentication on the protected directory using hydra**

use this syntax: 

![image](https://github.com/antsap01/SEC-335/assets/113813026/c82b99cc-c965-43fd-9d4e-31eb2650492e)

in this hydra is being used to bypass a protected directory. the http-get tells hydra to perform a http-get command so it can match passwords that are used to get into the protect directory. -m tell hydra that the directory it is search for in /admin. Without the -m the default would be "/" and it would generate false positives. 

**using hydra to find ssh passwords**

![image](https://github.com/antsap01/SEC-335/assets/113813026/d98249e2-fd94-4d91-bfd0-0d4ed5ea6207)

if successful you should see an output like this: 

![image](https://github.com/antsap01/SEC-335/assets/113813026/e920d327-b6b6-4755-b001-0cb5fba59cf3)

if you don't see a password this could mean that hydra didn't find any passwords associated with that user













