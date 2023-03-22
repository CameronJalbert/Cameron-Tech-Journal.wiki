# Mid-Term Guide For first half of SEC250

## **Explain and apply Confidentiality, Integrity and Availability:**

  The three letters in "CIA triad" stand for Confidentiality, Integrity, and Availability. The CIA triad is a common model that forms the basis for the development of security systems. They are used for finding vulnerabilities and methods for creating solutions.
The confidentiality, integrity, and availability of information is crucial to the operation of a business, and the CIA triad segments these three ideas into separate focal points. This differentiation is helpful because it helps guide security teams as they pinpoint the different ways in which they can address each concern. Ideally, when all three standards have been met, the security profile of the organization is stronger and better equipped to handle threat incidents.

***

**CONFIDENTIALITY:**

 Confidentiality involves the efforts of an organization to make sure data is kept secret or private. To accomplish this, access to information must be controlled to prevent the unauthorized sharing of data—whether intentional or accidental. A key component of maintaining confidentiality is making sure that people without proper authorization are prevented from accessing assets important to your business. Conversely, an effective system also ensures that those who need to have access have the necessary privileges.

**Example:** 

Those who work with an organization’s finances should be able to access spreadsheets, bank accounts, and other information related to the flow of money. However, the vast majority of other employees—and perhaps even certain executives—may not be granted access. To ensure these policies are followed, stringent restrictions have to be in place to limit who can see what.

***

**INTEGRITY:** 

Integrity involves making sure your data is trustworthy and free from tampering. The integrity of your data is maintained only if the data is authentic, accurate, and reliable. 

**Example:** 

If your company provides information about senior managers on your website, this information needs to have integrity. If it is inaccurate, those visiting the website for information may feel your organization is not trustworthy. Someone with a vested interest in damaging the reputation of your organization may try to hack your website and alter the descriptions, photographs, or titles of the executives to hurt their reputation or that of the company as a whole.

***

**AVAILABILITY:**

Even if data is kept confidential and its integrity maintained, it is often useless unless it is available to those in the organization and the customers they serve. This means that systems, networks, and applications must be functioning as they should and when they should. Also, individuals with access to specific information must be able to consume it when they need to, and getting to the data should not take an inordinate amount of time.

**Example** 

If there is a power outage and there is no disaster recovery system in place to help users regain access to critical systems, availability will be compromised. Also, a natural disaster like a flood or even a severe snowstorm may prevent users from getting to the office, which can interrupt the availability of their workstations and other devices that provide business-critical information or applications. Availability can also be compromised through deliberate acts of sabotage, such as the use of denial-of-service (DoS) attacks or ransomware.

***

## **Compare and contrast Symmetric and Asymmetric encryption:**

* **Symmetric Encryption:**

 Uses a unique key that must be shared between the people who need to receive the message

**Asymmetric Encryption:** 

Uses a pair of public keys and a private key to encrypt and decrypt messages when they are communicated.


* **Symmetric encryption** is an old technique, while **asymmetric encryption** is relatively new.

* **Asymmetric encryption** was introduced to complement the inherent problem of key sharing in the symmetric encryption model, by removing the need for key sharing through the use of a public-private key pair.

* **Asymmetric encryption** takes relatively longer than **symmetric encryption**.

### What is the major shortcoming of symmetric encryption?

**Your Answer:**

The distribution of the key, the way the book puts it is "if there are n parties involved with the communication, then there are n (n-1) keys to distribute'' and managing all these keys is difficult. As well as authenticity, it requires trust between both parties.

***

### Figure 8-3 

* illustrates how the symmetric key cryptography is used to ensure confidentiality of the message that is sent.

![](https://cdn.discordapp.com/attachments/817994588169830430/1088163209858515114/image.png)