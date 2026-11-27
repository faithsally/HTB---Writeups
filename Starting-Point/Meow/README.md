MEOW :HACK THE BOX WRITEUP


INTRODUCTION

The challenge introduces beginners to basic penetration testing concepts, including connecting to the HTB lab environment, identifying open ports and services, and exploiting an insecurely configured remote access service.
The main vulnerability in this machine is an exposed Telnet service that allows the root user to log in without a password.
In this writeup, I will walk through the steps I followed, from initial enumeration to retrieving the root flag.


Task 1: In cybersecurity, isolated environments—like Pwnbox or the vulnerable target machines—are often VMs. What does VM stand for?

ANSWER: Virtual Machine

A Virtual machine (VM) is a software based computer that emulates a physical computer has its own operating systems and has applications running inside an isolated environment on a  single shared physical computer


Task 2 : What tool do we use to interact with the operating system in order to issue commands via the command line, such as the one to start our VPN connection? It's also known as a console or shell.

Answer : Terminal

A terminal is a text-based interface that lets you control a computer by typing commands instead of clicking icons with a mouse.

Task 3 :What service do we use to form our VPN connection into HTB labs?

Answer : Openvpn

    • OpenVPN is an open Virtual Private Network  that creates an encrypted connection between your device and another network on the internet.
    • In HTB it allows us to connect to the HTB network and the machines .Without it we wouldn't be able to get the IP address of their machine 

Task 4 : What tool do we use to test our connection to the target with an ICMP echo request?

Answer : Ping

it is a network troubleshooting command used by computer A to check if computer  B can be reached over a network and measure how fast the connection is.

For example if i ping hackthebox.com i the terminal .if the connection is up the Hack The Box server will reply with icmp  data packets

Task 5 : What is the name of the most common tool for finding open ports on a target?

Answer : Nmap 

Nmap( Network Mapper) is a tool used to discover devices on a network , find open ports and identify the services,versions and operating system running on the target machine

Task 6 : What service do we identify on port 23/tcp during our scans?

Answer : Telnet

 it is a network protocol used for remote command-line access to a computer or network device.

Task 7 : What username is able to log into the target over telnet with a blank password?


Answer :  root
On this machine, the Telnet service is misconfigured and allows  the user root  to log in without a password.

Submit Single Flag: Submit the flag located in roots home directory

Answer : 

At this point we have the IP address of the target , 10.129.3.27 , and the fact that the username , root , can log in without a pasword on telnet 
First step is to scan the ports and services to see what is running on the target .We use nmap for this 

<img width="1287" height="648" alt="image" src="https://github.com/user-attachments/assets/1640e266-311f-412d-8e44-d0436daeb1e5" />


Nice ! from the Nmap scan we were able to find out that only one service was open , Telnet which was running on port 23 over TCP . From which the answer from question 6 can be seen .
Port 23 is the standard port used by Telnet. Since the service was accessible, the next step was to test whether valid login credentials could be obtained.

So now we try to establish a connection to the target using the telnet command , telnet <ip> <port> and then enter the username,root.
The login was successful without requiring a password.

<img width="860" height="853" alt="image" src="https://github.com/user-attachments/assets/d0da0b94-4bb0-4229-a298-1f1156de946f" />


The root account has the highest level of privileges on a Linux system. Being able to access it without authentication demonstrates a serious security misconfiguration.
We are now connected to the machine and the task was to recover the flag located in the root home directory.
We use the ls command to list the elements in the current directory.
The result shows a  flag.txt  file in existence , we use the  cat  command , we  cat flag.txt , to dislay the contents of the .txt file .
The flag was successfully retrieved, completing the machine.


<img width="1246" height="781" alt="image" src="https://github.com/user-attachments/assets/4b76b28d-e787-472b-8c3c-678cffaebb01" />


Attack Path Summary

The steps followed during this challenge were:
    1. Connected to the HTB VPN.
    2. Identify the target IP address.
    3. Perform Nmap enumeration.
    4. Discover the exposed Telnet service on port 23.
    5. Connect to Telnet.
    6. Log in as root using a blank password.
    7. List the contents of the root directory.
    8. Read flag.txt and complete the machine.

Key Lessons Learned through the challenge
Although Meow is a beginner-level machine, it introduced several important cybersecurity concepts.
    • Network enumeration: How to use Nmap to identify open ports and running services.
    • Service identification: Understanding the purpose of Telnet and its default port.
    • Authentication weaknesses: Recognizing the risks of accounts that allow access without passwords.
    • Linux commands: Using ls and cat to navigate and read files.
    • Privilege levels: Understanding the significance of gaining root access.
One important security lesson is that Telnet is an insecure remote access protocol because it does not encrypt communication. It should be replaced with secure alternatives such as SSH, alongside strong authentication controls


Conclusion
Meow was my first completed Hack The Box machine and a good introduction to practical penetration testing.
The challenge helped me understand the importance of enumeration before attempting exploitation. It also demonstrated how a seemingly simple configuration mistake, such as allowing passwordless root access through Telnet, can expose an entire system.
This experience gave me a foundation for approaching more challenging machines and continuing to develop my cybersecurity skills.


About the Author
Faith Sally
IT Student | Cybersecurity Enthusiast
GitHub: https://github.com/faithsally
