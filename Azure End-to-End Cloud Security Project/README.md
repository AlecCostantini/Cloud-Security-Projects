## Project Overview
This lab showcases using Microsoft Azure to become more familiar with the platform and its capabilities. My documentation shows the virtual environment setup, testing connectivity and ensuring it is made secure.

## Step 1. Azure setup and Windows Virtual Machine Deployment
Began by signing up and creating a free Azure account directly from the Microsoft website. Once completed, I was now inside the Azure platform and navigated to the virtual machines section to create a new Windows server machine. Going through the setup I made sure to select the Windows Server image for the machine. I followed along the remaining basic setup steps which included choosing a supported VM size, creating a username/password, and allowing RDP (Remote Desktop Protocol) to be a selected inbound port for the demonstration. Also made sure the correct virtual network was selected, this originally gave me an error when reviewing the settings.

<img width="775" height="87" alt="image" src="https://github.com/user-attachments/assets/796a7924-5703-49b6-8699-24742a24673f" />
<img width="717" height="131" alt="image" src="https://github.com/user-attachments/assets/248d4b2f-addf-4fe8-ab00-ebbfe870ff57" />

Images 1 & 2 VM Disk Image and Selected Port

## Step 2. RDP Connectivity and Hardening
Now the VM deployment was completed and ready to being connectivity testing via the RDP port that was purposefully left open. In a real world setting this would vulnerable since anyone could attempt to access the public IP address of the machine, however for testing purposes of this lab I wanted to show the RDP connection could be established and then hardened. I located the public IP address of the Windows Server machine and attempted the RDP connection via my host Windows machine. After putting in the username/password, the connection was successful via RDP. Back inside Azure, I needed to go inside the Windows server network security group where the security rules were located. The top high priority inbound rule showed RDP being allowed and active on any network. I deleted this rule altogether and tested the RDP connection again via mt host machine, this time it was unsuccessful. 

<img width="436" height="195" alt="image" src="https://github.com/user-attachments/assets/4b49063f-ed05-4436-8c9c-a3e32369b4c8" />
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/288fa60f-7a2b-47eb-a661-6b3f40bd12e4" />
<img width="970" height="37" alt="image" src="https://github.com/user-attachments/assets/7d656dcb-217f-43bd-9fc6-0d4ca1cb5956" />
<img width="545" height="213" alt="image" src="https://github.com/user-attachments/assets/4d289bff-0e2a-49ef-94d7-c59d533d170e" />

Images 3, 4, 5, & 6 Demonstrating the RDP Connection and Removal

## Step 3. Additional Rule Configuration
For this additional part of the project I wanted to try and create some additional rules and connect to the server via Bastion. This ended up being a lot of troubleshooting trying resolve the issues I was facing, also using chatGPT to assist me. I wanted to create inbound rules to allow HTTPS and SSH traffic. I created those rules but was then trying to establish another way to access the VM since the previous RDP connection was deleted. I began to mess around with Bastion, trying to learn how this connection worked. I created a new Bastion, but then realized there was already vnet-eastus-1-bastion available and the one being used to connect to the VM. I was still having issues getting a connection to establish, through troubleshooting more I found to create another inbound security rule to allow this Bastion RDP connection and make sure the source IP range matches that of the Bastion range of available IPs. Once I was able to get this all completed, I attempted connecting again via the Bastion and was able to access the server successfully. That is all that was done at this time for this initial project.

<img width="955" height="120" alt="image" src="https://github.com/user-attachments/assets/d90d6411-3e4a-41a5-8965-0c2d651d8e19" />
<img width="800" height="550" alt="image" src="https://github.com/user-attachments/assets/71de1831-1043-4693-8fa9-78a3b5dc9d2f" />

Images 7 & 8 Additional Rules and Bastion Connection

## Project Outcome
This project was designed to give me beginner hands on experience in an Azure cloud environment. In doing so I was able to create a Windows server machine and learn how this can be changed inside Azure. I gained experience inside the network security group creating rules and deploying Bastion for another method of RDP connection. The issues I was facing allowed me to keep troubleshooting and looking inside new parts of Azure, learning along the way, making this a very useful project in understanding cloud security.



