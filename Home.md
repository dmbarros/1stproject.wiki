# 1st AWS project
## Created on May 27, 2018

### The purpose of this project is to create a VPC and Internet Gateway with 1 Public and 1 Private subnet.
### The Public subnet will contain a NAT and a Bastion instances;
### The Private subnet will contain a private host, not accessible from the internet.
### The goal is to reach the private host through the bastion and successfully ping google.com
### The following steps were taken to setup the environment:



1. From AWS Services menu select "VPC" (under Networking & Content Delivery)
2. Once on VPC Dashboard select "Start VPC Wizard"
3. From the menu on the left select "VPC with Public and Private Subnets" and click the "select" button
4. On the next page update the following settings (leaving settings not mentioned on this tutorial with their default values):
	4.1.VPC Name: enter "1st Project VPC"
	4.2. Public subnet's IPv4 CIDR: change to "10.0.1.0/24"
	4.3. select the 1st availability zone on the list
	4.4. Public subnet name: enter "1st Project Public subnet"
	4.5. Private subnet's IPv4 CIDR: change to "10.0.2.0/24"
	4.6. select the same availability zone selected on step 4.3
	4.7. Private subnet name: enter "1st Project Private subnet"
	4.8. on the NAT options select "Use a NAT instance instead"
	4.9. Select t2.nano from the dropdown and "DSTIkey" (key previously generated) from the "key pair name" dropdown.
5. Click "Create VPC"
6. Click OK upon success message

7. go to EC2 Dashboard. Rename the t2.nano running instance to "1st Project NAT" 
8. click Launch instance to create you bastion
9. Select Amazon Linux AMI
10. select the free tier and move to "configure instance details"
	10.1. Network: select the VPC created in Step 4
	10.2. Subnet: select the public subnet created in step 4
	10.3. create a NAME tag "1st Project Bastion"
	10.4. click NEXT until you reach "Configure Security group"
	10.5. select Create New Security group and rename it as "1st Project Public SG"
	10.6. Ensure SSH on port 22 is allowed with 0.0.0.0/0 as well as ICMP with local addresses 10.0.0.0/16 as Source and click Review and Launch and then LAUNCH once details are validated.
	10.7. Once prompted for key pair select "choose an existing key pair and select the same key from step 4.9 (check the acknowledgment box and click launch instance
11. right click the instance, go to Networking and "Manage IP addresses. Select Allocate an Elastic IP.
12. On the Elastic IP menu select Associate address and select your bastion instance

13. back to the EC2 Dashboard right click the NAT instance >Networking >Change Security Groups and associate it to the Public security group newly created (removing the default)

14. now create a 3rd instance, using the steps 8-10.2, but this time create it on your private subnet
	14.1. create a NAME tag "1st Project PRV Instance"
	14.2. Once you reach "Configure Security Group" select create new and call it "1st Project PRV SG"
	14.3. Select SSH as type on port 22 and update the source IP to the private IP of your bastion
	14.4. Click review and launch
	
15. using an SSH tool (putty, MobaXterm) SSH into your bastion using the public IP and your key
16. SCP your key to the bastion. for this tutorial the key was moved to /home/ec2-user
	16.1. execute "ssh -i /home/ec2-user/DSTIkey.pem ec2-user@10.0.2.82" (connect to the private instance using your key)
	16.2 if you get an error saying Unprotected Private key file or "Permissions 0644 for '/home/ec2-user/DSTIkey.pem' are too open." go to the file and change permissions executing "chmod 0400 DSTIkey.pem" and try the ssh command again;
17. once you establish the connection to the Private host run "ping -c5 google.com".

### If all steps above were taken you should successfully get 5 packets back from google.com




