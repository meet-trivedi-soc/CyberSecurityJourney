What is CyberSecurity?
  Cybersecurity is the practice of protecting computer systems, networks, devices, and data from digital attacks, unauthorized access, damage, or theft. It covers a broad range of activities aimed at keeping information and infrastructure safe and functioning properly.

Types of Cyber Attacks?
  1. Phishing: Fraudulent emails or messages designed to trick users into revealing sensitive information like passwords or credit card numbers.
  2. Malware: Malicious software (viruses, worms, trojans) designed to damage, disrupt, or gain unauthorized access to a system.
  3. Ransomware: Malware that encrypts a victim's files and demands payment in exchange for the decryption key.
  4. DoS/DDoS: Overwhelming a system or network with traffic to make it unavailable to legitimate users.
  5. Man-In-The-Middle: An attacker secretly intercepts and possibly alters communication between two parties.
  6. SQL Injection:  Inserting malicious SQL code into input fields to manipulate or access a database without authorization.
  7. Cross-site Scripting(XSS): Injecting malicious scripts into trusted websites, which then execute in a victim's browser.
  8. Brute Force Attack: Repeatedly guessing passwords or encryption keys until the correct one is found.

CIA Triad?
  Confidentiality – keeping data private and accessible only to authorized users
  Integrity – making sure data isn't tampered with or corrupted
  Availability – ensuring systems and data are accessible when needed
  
Pillers of Cyber Security:
  1. People: Employees, awareness, and training; often the weakest link (e.g., falling for phishing).
  2. Process: The policies, procedures, and frameworks that guide how security is managed (incident response, risk management, compliance).
  3. Technology: The tools and systems used to defend against threats (like firewalls, encryption, MFA, and monitoring systems).

Attack scenario: WannaCry- Ransomware Attack

Attacker's machine: Kali Linux
VIctim machine: Windows 7

We have used inbuilt tools like Nmap and metasploit for this attack. In this attack a
ransomware named Wannacry was used to encrypt the files in the victim's system.The link
to the both malware file and kai linux is given below.

Now we are all set,
So the attack will be divided in 3 steps:

● Scanning the network and Finding the Vulnerable machine
● Exploiting the Vulnerability and getting access to the reverse shell
● Uploading and executing the WannaCry

Step 1: finding the ip of the system 
ifconfig

<img width="706" height="313" alt="image" src="https://github.com/user-attachments/assets/17a25fc9-a377-4c77-a9f8-8c086bb36aa6" />

Step 2: Scanning the system and finding the vulnerable machine

for this we use nmap to scan the system and to know what ports are opened and machines are working on which operating system. 

command: nmap -A -sV 192.168.80.0/24  (-A for OS Detection + Version Detection + default script + traceroute  &&   -sV for service version )

<img width="898" height="500" alt="image" src="https://github.com/user-attachments/assets/7f8f1488-9e18-4cb8-9e3b-13534ef07af4" />
<img width="900" height="487" alt="image" src="https://github.com/user-attachments/assets/60aa679f-6ed8-4b7f-9124-bbad0fddcc3a" />
<img width="907" height="498" alt="image" src="https://github.com/user-attachments/assets/10121afc-72f8-471f-a85b-f6b538bbf318" />
<img width="898" height="481" alt="image" src="https://github.com/user-attachments/assets/056c82d2-88d6-43e4-b174-c8f49e2e6554" />

From this screenshots I can see, the device with 192.168.80.130 IP address has the port 445 opened and its machine is running on the windows 7 operating system. So hence we have found our target. So we will be moving on to the next step.

Step 3: find vulnerability through target machine IP 

command: nmap --script vuln 192.168.80.130

<img width="1035" height="616" alt="image" src="https://github.com/user-attachments/assets/222bfc94-a5dd-44df-9f51-83f9ce094089" />

from the image we can see, 445 port number is opened and when we run vulnerable script smb-vuln-ms17-010 is critical Risk factor: HIGH
       A critical remote code execution vulnerability exists in Microsoft SMBv1 servers (ms17-010).

Step 4: Exploiting the vulnerability and getting access to the reverse shell

for that we use inbuilt metasplote
command: msfconsole
command: search ms17-010

<img width="960" height="601" alt="image" src="https://github.com/user-attachments/assets/12173221-ff7c-4256-bb96-80db487839cc" />
<img width="1021" height="642" alt="image" src="https://github.com/user-attachments/assets/3dbc76a3-312d-4d85-a2b7-19ba5bf79638" />

we search different types of exploitery from them we use **exploit/windows/smb/ms17_010_eternalblue**  for attacking

We have used the ‘use’ command to load the exploit.
command: use exploit/windows/smb/ms17_010_eternalblue

from that we use show options

command: show options

<img width="1111" height="647" alt="image" src="https://github.com/user-attachments/assets/1aa86e45-08e9-42c4-8e4c-ba1eaeec7a30" />

Step 5: setting up the remote host(RHOST):

RHOSTS (REMOTE HOST): Here we will write the IP address of our target computer. Here we will put the ip of the vulnerable machine that we have got from the nmap network machine.

command: set RHOSTS 192.168.80.130

<img width="1056" height="535" alt="image" src="https://github.com/user-attachments/assets/0f8b5157-9962-43c2-8bf4-e4f410d80f2b" />

now run it, it will established the connection and it is hacked. We control whole system.
