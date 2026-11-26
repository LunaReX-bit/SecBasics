#### Events vs Alerts vs Incidents
Events - action that taken place  
Ex: Logged into system, 2fa password used or authenticated via 2fa

Alerts - notifications on suspicious actions  
Ex: More than 5 failed 2fa auths in last 30 minutes

Incidents - Finding out that attacker or intruder accessed the system or possibly accessed the system  
Ex: after failed attempts, attacker accessed system 


https://github.com/abhinavkakku/Cyber_Security_Interview_Questions

<br> 

#### Symmetric vs Asymmetric Cryptography
Symmetry - same key used to encrypt and decrypt data  
Asymmetry - different key used to encrypt and decrypt

Examples
- 7 zip encrypted files uses same key to encrypt and decrypt - AES encryption
- RSA uses public key to encrypt and private key to decrypt

<br>

#### Cyber Kill Chain
kill chain means steps of events attacker uses to compromise the system that defender or security team uses it to break that chain at any stage as early as possible

Real Wolves Don't Eat In Cold Areas  
- Reconnaissance/ recon - data harvest or data collection
- Weaponization - Creating the malware
- Deliver - Delivering that malware to end user machine
- Exploit - Using existing vulnerability when user clicks link (that triggers) runs malicious code
- Installation - malware running that opens backdoor
- Command and Control C2 - network communication from victims machine to attackers; remote access
- Actions on Objectives - Attacker steals company data
