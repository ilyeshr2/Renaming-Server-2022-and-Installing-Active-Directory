<h1>Lab 2: Renaming Windows Server 2022 and Installing Active Directory</h1>

In this home lab, we will **Rename our Windows Server 2022** and we will be **Installing Active Directory** in our virtual environment. I'll be using the same setup from our last lab [Lab 1: Installing VirtualBox and Server 2022](https://github.com/ilyeshr2/Installing-VirtualBox-and-Server-2022)
<h2>Objectives</h2>

It serves as a practical demonstration of key IT administrative tasks, such as configuring server names, setting up Active Directory, and managing domain services.



---

<h2>Documentation</h2>

Let's rename our computer to keep things simple. To do so, open Server Manager, click on "Local Server"




1.
<p align="center">
<img src="media-lab2/1.png" height="100%" width="100%" alt="Disk Sanitization Steps"/>
<br />
<br />


Click on the "**Computer name**" (you should see a diff name i have already changed mine) 

2.
<p align="center">
<img src="media-lab2/2.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Select “**Change**”.

3.
<p align="center">
<img src="media-lab2/3.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

We will rename the computer to "your-country-code"-"DC(domain controlle)" i will name mine "MTL-DC-01" since i am in montreal and then click "**OK.**" A prompt will appear asking you to restart your virtual machine, which is normal. Click "**OK,**" then select "**Restart Now**" to apply the changes.

4.
<p align="center">
<img src="media-lab2/4.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />


5.
<p align="center">
<img src="media-lab2/5.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Proceed to log in the same way as before. Once you’ve logged into your administrator account, verify the renamed computer by following the same steps, you should now see "**MTL-DC-01**.”

7.
<p align="center">
<img src="media-lab2/6.png" height="100%" width="100%" alt="Disk Sanitization Steps"/>
<br />
<br />

Next, we will install **Active Directory** on our **WS2022**. 
<br />

Open Server Manager, click on "**Manage**" in the top right corner, then select "**Add Roles and Features.**" 

8.
<p align="center">
<img src="media-lab2/7.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Click "**Next,**" then choose "**Role-based or feature-based installation**" and click "**Next**" again to proceed.

9.
<p align="center">
<img src="media-lab2/8.png" height="100%" width="100%" alt="Disk Sanitization Steps"/>
<br />
<br />



10.
<p align="center">
<img src="media-lab2/9.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />



11.
<p align="center">
<img src="media-lab2/10.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Select "**Active Directory Domain Services,**",  click "**Next**" to continue.

12.
<p align="center">
<img src="media-lab2/11.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Click "**Add Features**" when prompted. After that, click "**Next**" to continue.

13.
<p align="center">
<img src="media-lab2/12.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />


14.
<p align="center">
<img src="media-lab2/13.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Click "**Next**" to continue.

15.
<p align="center">
<img src="media-lab2/14.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Click "**Next**" to continue.

16.
<p align="center">
<img src="media-lab2/15.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Finally select “**Install**”.

17.
<p align="center">
<img src="media-lab2/16.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Select “**Promote this server to a domain controller**”.

19.
<p align="center">
<img src="media-lab2/17.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Select "**Add a new forest**" and enter "**Harrache.com**" as the root domain name. Then click "**Next**" to proceed.

20.
<p align="center">
<img src="media-lab2/18.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Create a password for our Directory Service Restore Mode (DSRM) then click “**Next**”. 

21.
<p align="center">
<img src="media-lab2/19.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

We can uncheck “Create DNS delegation” since we are in a privat lab then click “Next” then “Install”.

22.
<p align="center">
<img src="media-lab2/20.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />



23.
<p align="center">
<img src="media-lab2/21.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

After this process, the virtual machine will restart to install Active Directory Domain Services. Once the restart is complete, sign back in. 
You will notice that the domain controller is now listed as "HARRACHE\Administrator." Go ahead and sign in to your account using the domain credentials.

24.
<p align="center">
<img src="media-lab2/22.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Once signed in, with Server Manager open, click on "**Tools**" in the top right corner, then select "**Active Directory Users and Computers**" from the dropdown menu.

25.
<p align="center">
<img src="media-lab2/23.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Congratulations we have successfully created a domain controller (**Harrache.com**) with Active Directory installed! 

26.
<p align="center">
<img src="media-lab2/24.png" height="100%" width="100%" alt="Disk Sanitization Steps"/>
<br />
<br />

  [Next Lab 3 : Active Directory Account Creation, CMD Commands]()


