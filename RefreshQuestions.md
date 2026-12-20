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

<br>

#### Encryption vs encoding vs hashing vs salting
Encryption - To protect the data from unauthorized parties i.e. for confidentiality / secrecy purposes.
Where raw plain data is changed to cipher text with a key and can be changed to original form by using the same key
2 way process for data protection

Encoding - 2 way process and can get original data out of encoded data without key. It's main purpose if for storing, transmitting and receiver understanding. It's for format not secrecy.

Hashing - is mainly for integrity purposes, password protection . I way process. You cannot get original data from hashed conetnt.

Salting - Salting means adding a random value to the input before hashing it, so the same input doesn't always produce the same hash.
User A: hash(salt_A + "Summer2026")
User B: hash(salt_B + "Summer2026")


#### Vulnerability vs threat vs exploit vs impact vs risk  
Vulnerability - loophole or weakness in resources (system or human)

Threat - danger, that can cause harm

Exploit - method or command, or code used to attack by taking advantage of vulnerability 

Impact - amount of damage done

Risk - Likelihood or probablity that threat expolit vulnerbilty and that can cause damage

