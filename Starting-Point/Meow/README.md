# Hack The Box – Meow

## Beginner Linux Enumeration and Telnet Exploitation

| Detail | Information |
|---|---|
| Platform | Hack The Box |
| Machine | Meow |
| Difficulty | Very Easy |
| Operating System | Linux |
| Status | Retired |
| Focus | Nmap, Telnet, Linux Fundamentals |

## 1. Introduction

Meow is a Very Easy Linux machine on Hack The Box and was my first completed HTB machine.

The challenge introduces beginners to practical penetration testing concepts, including connecting to the HTB lab environment, identifying open ports and services, and exploiting an insecurely configured remote access service.

The main vulnerability is an exposed Telnet service that allows the root user to log in without a password.

In this writeup, I will walk through the steps I followed, from initial enumeration to retrieving the root flag.

## 2. Initial Concepts and Task Questions

Before interacting with the target, the machine introduces several fundamental concepts.

**Task 1: What does VM stand for?**

Answer: Virtual Machine.

A Virtual Machine is a software-based computer that runs its own operating system and applications within an isolated environment on a physical computer.

**Task 2: What tool allows us to issue commands through a command-line interface?**

Answer: Terminal.

A terminal is a text-based interface that allows users to interact with an operating system by entering commands.

**Task 3: What service do we use to establish a VPN connection to HTB labs?**

Answer: OpenVPN.

OpenVPN establishes an encrypted connection between our computer and the HTB lab network, allowing us to reach the assigned target machines.

**Task 4: Which tool uses ICMP echo requests to test connectivity?**

Answer: Ping.

Ping checks whether another device is reachable over a network and measures the response time.

**Task 5: What is the most common tool for discovering open ports?**

Answer: Nmap.

Nmap (Network Mapper) is used to discover hosts, identify open ports and detect services running on a target.

**Task 6: Which service was identified on port 23/tcp?**

Answer: Telnet.

Telnet is a protocol that provides remote command-line access to another computer.

**Task 7: Which username can log in through Telnet using a blank password?**

Answer: root.

The machine allows the root account to log in through Telnet without a password.

## 3. Enumeration

After connecting to the HTB VPN, I obtained the target IP address:

`10.129.3.27`

The first step was to identify which ports and services were running on the target.

I used Nmap to scan the machine.

**Command:**

```bash
nmap -A -O -T4 -p- 10.129.3.27
```

The scan identified an open TCP port:

- **Port:** 23
- **State:** Open
- **Service:** Telnet

  ![Nmap Scan](../../Screenshot%20From%202026-11-26%2022-41-46.png)
  

Port 23 is the standard port used by Telnet. Since the service was accessible, the next step was to test whether the target allowed a login.

## 4. Initial Access – Telnet

From the enumeration results, I knew that Telnet was running on port 23.

I attempted to connect using the Telnet client.

**Command:**

```bash
telnet 10.129.3.27 23
```

After establishing the connection, the machine presented a login prompt.

I entered the username:

```text
root
```

The login was successful without requiring a password.

### Why was this significant?

The root account has the highest level of privileges on a Linux system. Being able to access it without authentication demonstrates a serious security misconfiguration.

I had successfully obtained root access to the target machine.


![Telnet Login](../../Screenshot%20From%202026-11-26%2022-44-32.png)

## 5. Retrieving the Root Flag

After logging in, the objective was to locate the flag in the root user's home directory.

I used the `ls` command to list the contents of the current directory.

```bash
ls
```

The output revealed a file named:

```text
flag.txt
```

I then used the `cat` command to display its contents.

```bash
cat flag.txt
```

The flag was successfully retrieved, completing the machine.

![HTB Completion](../../Screenshot%20From%202026-11-26%2022-57-17.png)

*Note: The actual flag value is intentionally omitted from this public writeup.*

## 6. Attack Path Summary

The steps followed during this challenge were:

1. Connect to the HTB VPN.
2. Identify the target IP address.
3. Perform Nmap enumeration.
4. Discover the exposed Telnet service on port 23.
5. Connect to Telnet.
6. Log in as root using a blank password.
7. List the contents of the root directory.
8. Read `flag.txt` and complete the machine.

## 7. Key Lessons Learned

Although Meow is a beginner-level machine, it introduced several important cybersecurity concepts.

- **Network enumeration:** Using Nmap to identify open ports and running services.
- **Service identification:** Understanding Telnet and its default port.
- **Authentication weaknesses:** Recognizing the risks of accounts that allow access without passwords.
- **Linux commands:** Using `ls` and `cat` to navigate and read files.
- **Privilege levels:** Understanding the significance of root access.

One important security lesson is that Telnet does not encrypt communication. It should be replaced with secure alternatives such as SSH, alongside strong authentication controls.

## 8. Conclusion

Meow was my first completed Hack The Box machine and a good introduction to practical penetration testing.

The challenge helped me understand the importance of enumeration before attempting exploitation. It also demonstrated how a simple configuration mistake, such as allowing passwordless root access through Telnet, can expose an entire system.

This experience gave me a foundation for approaching more challenging machines and continuing to develop my cybersecurity skills.

---

## About the Author

**Faith Sally**

IT Student | Cybersecurity Enthusiast

GitHub: [faithsally](https://github.com/faithsally)
