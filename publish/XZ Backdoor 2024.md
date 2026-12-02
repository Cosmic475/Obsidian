
---
![[Pasted image 20261202170522.png|469]]

---

## Origin
---
- XZ Utils is a compression library installed by default on a variety of linux distributions.
- Liblzma is an API depended on by a vast number of other pieces of software

One piece of software which depended on Liblzma is SSH Daemon which is responsible for listening to SSH requests on port 22
- Importantly, SSHD runs on the root access to the hardware, and then passes reduced privileges onto the client
- Has to bind to port 22, which is privileged on UNIX systems


## Jia Tan
---
- Began making progressively large contributions to the XZ project
- Gains reputation as being a genuinely knowledgeable developer
- Finally is allowed to contribute to release versions
- Sock puppet accounts pressuring the developer to hand over the reigns


## How the exploit actually worked
---
- The patch included a variety of test files to see how the program would respond to a variety of malformed requests, one of which was complete junk (some degree of regex) and eventually gets expanded into the main XZ library
- When XZ is run, it has a few background checks such as the OS it is running on, and that its working on SSHD. It then also checks if the special key has been used (PKI)

- NOT cyber terrorism - only a single private key could send payloads
Potentially state backed sabotage



# CVE-2024-3094
---
Microsoft developer Andres Freund found it due to the slight slowdown with processing SSH requests. However, when the volume of data is excessive this became a much larger problem


Human centred tenacity from both sides, persistent attacker


APT29


Still firewalled as a mitigation



Research futher: Implement a version of the attack myself using virtual environments
