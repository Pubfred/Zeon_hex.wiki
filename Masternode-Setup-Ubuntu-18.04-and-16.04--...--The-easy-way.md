
Let's say my Masternode name will be  **Alice**


A main PC – it will run the control wallet, hold your ZEON and can be turned on and off 
without affecting the masternode. 

Masternode Server (VPS – the computer that will be online 24/7 and have Static IP) 
A unique IP address for your VPS (For security reasons, you’re are going 
to need a different IP for each masternode)



## Setup VPS Ubuntu 16.04 or 18.04

Login to your Vps ... 

git clone https://github.com/Pubfred/Zeon_Master_setup.git

cd Zeon_Master_setup

bash Zeon_Master_setup.sh

You will get this :
![Screenshot](https://github.com/Pubfred/Zeon_hex/blob/master/png/Mas_setup_1.png)




## Setup Your Windows Qt wallet 

Requirements for ZEON masternode:
5,000/15,000/25,000 ZEON

Download, unzip , launch and let synchronise ZEON QT wallet on your local PC.

For Windows 64 bit  
https://github.com/Pubfred/Zeon_hex/releases/download/v2.1.0.1/zeon_windows-x64-daemon_qt_64.zip

For Windows 32 bit  
https://github.com/Pubfred/Zeon_hex/releases/download/v2.1.0.1/zeon_windows-x32-daemon_qt_32.zip


In Tools ---> Console type : 

getaccountaddress   **Alice**    (This is the ZEON address where to send 5,000/15,000/25,000 ZEON )

In Send --->  Send to

Send   5,000/15,000/25,000  to the above address 


In Tools ---> Console type :

masternode outputs   (This is the **txhash**  and the **outputidx** )

In Tools  ---->  Open Masternode Configuration File : 
put the line with your values from VPS setup : 

**Alice**      **IP**:32222      **Masternode_Private_Key**     **txhash**     **outputidx**

Restart wallet  and then : 

In Tools ---> Console

startmasternode alias false **Alice** 


### Back To VPS 

Type  nodemon.sh 

A message “masternode successfully started” should appear

Crtl C   to exit nodemon 

# Congratulations! 
You have successfully created your masternode!


<a href="https://www.vultr.com/?ref=7587756"><img src="https://www.vultr.com/media/banner_2.png" width="468" height="60"></a>

  
  
 ZEON :  ZYFbfTSABh7hq2guBzSpkmiJGABX4NhLp9

