Hacking environment setup using Docker 

Pre requisites 
- Have docker desktop installed properly 
- have WSL 2 installed properly and enabled to use WSL 2 engine under general settings in docker desktop 
- Make sure you have permission to run docker commands on your machine 

-  Docker 
1.  Open up a terminal I am using powershell
2.  Create your isolated docker network by using the command below 

docker network create --driver bridge pentest-lab



- Kali Linux 

1.  Now we need to run our kali linux in our container on our isolated network which you can do by running the command  below 

docker run -it --name kali --network pentest-lab kalilinux/kali-rolling bash
![image](https://github.com/user-attachments/assets/8b183a1e-7c0e-42af-b46e-708a077443f7)




- Vulnerable machines 