Molly, Anthony, J


Chosen organization: Burlington Beer Company


![image](https://github.com/antsap01/SEC-335/assets/113813026/c5dcb146-976b-4b0d-b78e-c4148831160c)

This screenshot shows us using the Harvester on burlingtonbeercompany.com and outputting the data to burlingtonbeer.txt 

![image](https://github.com/antsap01/SEC-335/assets/113813026/8dab9372-1607-49fd-be81-ff93cbaaa598)


This screenshot shows the results of the Harvester running as seen in the previous screenshot. The one site identified is https://burlingtonbeercompany.com
https://sitereport.netcraft.com/?url=https://www.burlingtonbeercompany.com
These are the results of Netcraft scanning the burlingtonbeercompany website. 


Metagoofil Section:

![image](https://github.com/antsap01/SEC-335/assets/113813026/7720626c-73d1-453e-958e-233295ad2f76)

Ran update on Kali

![image](https://github.com/antsap01/SEC-335/assets/113813026/906e4073-c1c0-4f36-98ff-b600cee3eadc)


Installing metagoofil

![image](https://github.com/antsap01/SEC-335/assets/113813026/dd0508dd-3042-4030-8c42-08ef861b1f89)


Make sure to make a directory so the `metagoo_out/file.txt` section of the code works properly and doesn’t give you an error.

![image](https://github.com/antsap01/SEC-335/assets/113813026/dde1662e-8a1c-4e7f-83fa-39321c937258)


This screenshot shows us running the provided Metagoofil command with the burlingtonbeercompany URL.

![image](https://github.com/antsap01/SEC-335/assets/113813026/8f68631f-699c-4c00-bf2c-9709c8739533)

This screenshot shows the text file with the results of the burlingtonbeercompany Metagoofil scan.

![image](https://github.com/antsap01/SEC-335/assets/113813026/f0d5c87c-9857-445f-80eb-affd6178910b)

This is a screenshot of download.bash. Note that we added -L to the curl syntax because this PDF link redirects to another link, and -L, or “location”, tells curl to follow the redirect.

![image](https://github.com/antsap01/SEC-335/assets/113813026/0ecdb4af-9c6f-4fce-bb89-fb5da4cf839a)


This is a screenshot of download.bash running successfully.

![image](https://github.com/antsap01/SEC-335/assets/113813026/b490f419-7ff5-462b-963b-fe1aab3151bc)

Here is a screenshot of the PDF properly named in the results folder.

![image](https://github.com/antsap01/SEC-335/assets/113813026/cfbb89db-b8c5-49cf-a02c-739e45a20e22)


This screenshot shows the exiftool install.

![image](https://github.com/antsap01/SEC-335/assets/113813026/563b51a2-dc86-480f-b18d-5d17ef369ee5)


This screenshot shows the exiftool running on the PDF we downloaded. 

![image](https://github.com/antsap01/SEC-335/assets/113813026/09c08117-d2e1-4926-9975-f902cda4b1c8)


This screenshot shows the second exiftool command that will run on all the PDFs we have in the directory (note that we only have one). 


Further Notes (results acquired from Metagoofil)

IPs/networks to scan: 192.186.99.34, 198.49.23.144, 198.49.23.145, 182.185.159.144, 198.185.159.145

Systems to scan: see above IPs + [www.burlingtonbeercompany.com:ext-cust.squarespace.com](about:blank)

People to investigate: 
Joe Lemnah, owner as found on company’s website
https://www.linkedin.com/company/burlington-beer-company
With a LinkedIn login, we can see more employees of the company
Website is hosted by Squarespace