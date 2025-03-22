# Hacking environment setup using Docker 

## Pre requisites 
- Have docker desktop installed properly 
- have WSL 2 installed properly and enabled to use WSL 2 engine under general settings in docker desktop 
- Make sure you have permission to run docker commands on your machine 

##  Docker 
1.  Open up a terminal I am using powershell
2.  Create your isolated docker network by using the command below 

docker network create --driver bridge pentest-lab

3.  to set up nmap use the command 

apt update 
apt install nmap 


##  Kali Linux 

1.  Now we need to run our kali linux in our container on our isolated network which you can do by running the command  below 

docker run -it --name kali --network pentest-lab kalilinux/kali-rolling bash
![image](https://github.com/user-attachments/assets/8b183a1e-7c0e-42af-b46e-708a077443f7)




- Vulnerable machines 
1. To set up  the vulnerable machine use the commands below 

docker pull bkimminich/juice-shop
docker run -d --name juice-shop --network isolated_network -p 3000:3000 bkimminich/juice-shop

2. This will map this vulnerable web app onto your local host 3000
![image](https://github.com/user-attachments/assets/8e83f16c-76b0-440c-84d7-67fcf856de7b)


## Understanding the setup 
docker network which is isolated will be running on a subnet of my IP 

so the two containers will be running on the subnet which will not have access to the IP form within the subent

![image](https://github.com/user-attachments/assets/67d34a6f-e987-4c13-8162-381e290c15fd)


