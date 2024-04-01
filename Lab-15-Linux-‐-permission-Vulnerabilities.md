## SUID programs 

Create this program and compile it with gcc 

![image](https://github.com/antsap01/SEC-335/assets/113813026/7a359444-b71f-47b2-ba5b-66e4e1a34395)

![image](https://github.com/antsap01/SEC-335/assets/113813026/58f2d97a-8121-49eb-b0f4-81847b886013)

Once this is complete you can run these command to get a user from the command: 

![image](https://github.com/antsap01/SEC-335/assets/113813026/55c5eb93-c8a3-486c-911d-490d4feddfa5)

## Changing ownerships of programs

In this case we are changing the programs permission to be owned by the user root and the group root 

To do this we need to run this command: 

![image](https://github.com/antsap01/SEC-335/assets/113813026/3d31064a-4394-4a1e-9138-f417b8253930)

This will change the permissions to look like this: 

![image](https://github.com/antsap01/SEC-335/assets/113813026/4b0fb2ec-357f-4112-aef6-448986287da5)

## Method for finding all suid programs across a kali system

To do this run a command that looks like this: 

![image](https://github.com/antsap01/SEC-335/assets/113813026/c79ed00b-2582-40e5-b382-13c4750ebc2b)

The output should spit out all the programs that have SUID permissions. Here is an example: 

![image](https://github.com/antsap01/SEC-335/assets/113813026/767bc3de-dd81-4b7e-91ba-1699add9d577)

This can be used to hunt down some SUID programs that are hidden on a system

## Finding world writable files: 

To find any world writable files on a system use the following command:

`find / -perm /o=w`

you can use swithces such a type followed along with f or d to look for files or directories: for example, this command looked for world writable files:

![image](https://github.com/antsap01/SEC-335/assets/113813026/5b269fc4-a714-4eff-adc6-c75135ad5987)



