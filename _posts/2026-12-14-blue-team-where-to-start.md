---
title: "Blue Team: Where to Start"
date: 2026-12-14 00:00:00 +0800
categories: [Blue Team, Fundamentals]
tags: [blue-team, cybersecurity, beginner]
toc: true
---

Text: A beginner's guide by someone who is still learning.

Hi!

Before we begin, this blog is simply my suggestion on how to start exploring the Blue Team side of cybersecurity.

As someone who comes from a Computer Networking background and is still learning about cybersecurity, I would like to share my learning journey, the platforms I explored, and some tools that might help you along the way.

Hopefully, by the end of this blog, you will have a better understanding of what Blue Team is and where you can begin.

I hope you enjoy it!

---

### LETS BEGIN!

### what is Blue team?

![image.png](/defensive-blog/assets/img/blue-team/032f8fcd27eb.png)

I was literally like him in the meme. 😂

So, what exactly is Blue Team?

Blue Team refers to the defensive side of cybersecurity that focuses on protecting an organization's networks, systems, and data from cyberattacks.

In simpler words, imagine someone trying to break into your house.

The Red Team plays the role of someone trying to break in to test your security, while the Blue Team is responsible for protecting the house, detecting suspicious activities, investigating what happened, and preventing further damage.

#### **What does a Blue Team actually do?**

Blue Team is not just about monitoring alerts or looking at logs.

Some of their responsibilities include:

- Monitoring suspicious activities.
- Detecting cyberattacks.
- Analysing security logs.
- Investigating security incidents.
- Performing digital forensics.
- Responding to security incidents.
- Improving an organization's security and detection capabilities.

There are also different areas within Blue Team that you can explore, such as:

- Security Operations Center (SOC)
- Digital Forensics and Incident Response (DFIR)
- Threat Hunting
- Detection Engineering
- Cyber Threat Intelligence (CTI)
- Security Engineering

You don't have to decide which area you want to specialize in right now. Explore first and discover what interests you!

---

---

### WHERE TO START?

One of the biggest questions I had when I first started was:

> **"I want to learn Blue Team, but where should I start?"**
> 

There are so many tools, platforms, courses and certifications available that it can be overwhelming.

So, here are some platforms that I explored and would recommend to someone who is just getting started.

#### 1. KC7

```jsx
official link: https://kc7cyber.com/
```

If you have absolutely no idea where to start, I would really recommend trying KC7 first.

![image.png](/defensive-blog/assets/img/blue-team/d63e742421a5.png)

##### **But why KC7?**

KC7 introduces you to cybersecurity investigations in a fun and interactive way.

Instead of just reading theories, you get to investigate incidents through story-based scenarios, where you act as a security analyst and discover what happened using the available data.

Are you familiar with SQL queries?

If yes, that knowledge might help you here!

> KC7 uses **KQL (Kusto Query Language)** to search and analyse data.
> 

But don't worry if you have never heard of KQL before. You don't need to master it before starting because you can learn it throughout the investigation.

 

#### what KC7 offer?

- Basic security investigation.
- Log analysis.
- Writing KQL queries.
- Identifying suspicious activities.
- Connecting different pieces of evidence.
- Developing an investigation mindset.

#### **How do you get started?**

When I registered, I was greeted with something like this:

![image.png](/defensive-blog/assets/img/blue-team/8e541d87d802.png)

You don't need to worry too much about where to begin. You can start with the introductory security investigation.

![image.png](/defensive-blog/assets/img/blue-team/29be0533472c.png)

You can also explore different games or follow a career path.

![image.png](/defensive-blog/assets/img/blue-team/f5bb4228468b.png)

Personally, I like having a structured learning path because sometimes I don't know what I should learn next.

Having something to guide me makes the learning process much easier.

---

#### 2. BTLO (Blue Team Labs online)

```jsx
official link: https://blueteamlabs.online/
```

After exploring KC7, you might already have a general idea of how a security investigation works.

So, what's next?

![image.png](/defensive-blog/assets/img/blue-team/bc296c1fb224.png)

What I did was explore Blue Team Labs Online, also known as BTLO.

![image.png](/defensive-blog/assets/img/blue-team/b77baae75eb5.png)

BTLO provides practical cybersecurity challenges and investigations where you can explore different areas of defensive cybersecurity.

You can explore challenges related to:

- Digital Forensics
- Incident Response
- Security Operations
- Threat Intelligence
- Reverse Engineering

##### Why would I recommend BTLO?

Unlike guided investigations, some challenges require you to figure things out independently.

You might be given an evidence file and several questions to answer.

The interesting part is that you need to figure out:

- What type of evidence am I looking at?
- Which tool should I use?
- How do I analyse this evidence?
- What information can I extract from it?

This is where you start exploring different cybersecurity tools.

Don't worry if you don't know which tool to use at first. Searching, reading documentation and experimenting with tools are also part of the learning process.

---

#### 3. Cyberdefenders

```jsx
official link: https://cyberdefenders.org/
```

Another platform that I would recommend exploring is CyberDefenders.

![image.png](/defensive-blog/assets/img/blue-team/2a2535d891e7.png)

CyberDefenders provides hands-on cybersecurity labs that allow you to practise your investigation skills through realistic scenarios.

You may encounter different types of evidence, such as:

- Network packet captures.
- Windows event logs.
- Memory dumps.
- Disk images.
- Phishing emails.
- Malware samples.

##### **Why CyberDefenders?**

It gives you an opportunity to explore investigations in more depth.

Instead of simply finding the answer to a question, try to understand the entire incident.

Ask yourself:

- What happened?
- How did it happen?
- When did it happen?
- Which system was affected?
- What evidence supports my findings?
- What did the attacker do?

These questions help you develop the mindset of a security analyst.

You don't necessarily have to complete KC7 and BTLO before exploring CyberDefenders. This is simply the learning progression that I would suggest.

---

#### HOW DO I KNOW WHICH TOOL TO USE?

Here is a simple cheat sheet that might help you when doing Blue Team labs.

| Evidence | Suggested tool | Used when? |
| --- | --- | --- |
| `.pcap` / `.pcapng` | Wireshark | Analyse network traffic |
| `.evtx` | Event Viewer, Chainsaw, EvtxECmd | Investigate Windows events |
| Memory dump | Volatility 3 | Analyse RAM and processes |
| `.E01` | Autopsy | Investigate disk contents |
| Encoded text | CyberChef | Decode or transform data |
| Suspicious IP address | AbuseIPDB, VirusTotal | Check IP reputation |
| File hash | VirusTotal | Check for known malware |
| Windows Registry | Registry Explorer | Investigate registry artifacts |
| `.pf` (Prefetch) | PECmd | Identify program execution |
| `$MFT` | MFTECmd | Investigate file metadata |
| Security logs | Splunk, Elastic | Search and correlate logs |
| `.exe` / `.dll` | PEStudio, Detect It Easy | Perform static malware analysis |
| Disk image | FTK Imager | Acquire and extract evidence |
| Memory dump | MemProcFS | Explore memory artifacts |

These are just starting points. There are many other tools that can help you analyse the same evidence.

---

#### **Learn with a purpose.**

The objective is not to memorize every cybersecurity tool but to understand how to investigate and solve problems.

If you encounter a malware sample, do not execute it on your personal computer. Use a properly isolated analysis environment.

---

#### **DO I NEED TO LEARN ALL THESE TOOLS FIRST?**

![image.png](/defensive-blog/assets/img/blue-team/b83fb5880550.png)

**NO!**

When you first explore Blue Team, you might discover hundreds of cybersecurity tools.

But please don't pressure yourself to learn everything before starting your first lab.

My suggestion is to learn the tools whenever you need them.

For example:

1. Choose a lab.
2. Understand the scenario.
3. Read the questions.
4. Identify the evidence provided.
5. Research which tool can help you.
6. Learn how to use that tool.
7. Analyse the evidence.
8. Document your findings.
9. Move on to the next challenge.

---

#### MY SUGGESTED LEARNING PATH

| Stage | Focus |
| --- | --- |
| 01 | Understand what Blue Team is |
| 02 | Start guided investigations with KC7 |
| 03 | Explore different challenges in BTLO |
| 04 | Explore deeper investigations with CyberDefenders |
| 05 | Learn forensic and security tools along the way |
| 06 | Build your own Blue Team lab |
| 07 | Create projects and document your findings |
| 08 | Explore your preferred Blue Team specialization |

Remember, this is not an official roadmap. It is simply a suggestion based on my own learning journey.

You can always adjust it according to your interests and learning pace.

---

#### **ADDITIONAL READING RESOURCES**

##### **1. Blogs & Articles**

| Resource | What you can learn | Link |
| --- | --- | --- |
| LetsDefend Blog | SOC and Blue Team fundamentals | `https://letsdefend.io/blog` |
| CyberDefenders Glossary | Cybersecurity terminology | `https://cyberdefenders.org/cybersecurity-glossary/` |
| The DFIR Report | Real-world incident investigations | `https://thedfirreport.com/` |
| Blue Team Toolkit | Investigation techniques and tools | `https://blueteam.ryanheavican.com/` |

##### **2. Technical References**

| Resource | What you can learn | Link |
| --- | --- | --- |
| MITRE ATT&CK | Attacker tactics and techniques | `https://attack.mitre.org/` |
| Microsoft Learn – KQL | KQL fundamentals | `https://learn.microsoft.com/en-us/kusto/query/` |
| Microsoft Sysmon | Windows activity monitoring | `https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon` |
| Microsoft Incident Response | Incident response fundamentals | `https://learn.microsoft.com/en-us/security/operations/incident-response-overview` |
| Incident Response Playbooks | Incident response procedures | `https://learn.microsoft.com/en-us/security/compass/incident-response-playbooks` |

---

#### FINAL WORDS

If you are interested in Blue Team but don't know where to start, I hope this blog gives you some direction.

**I'm still learning too.**

There will be times when you cannot answer a question, don't understand a log, or spend hours trying to figure out how a tool works.

That's part of the process.

> You don't need to know everything to get started.
> 

> Start with one investigation, one tool, and one question at a time.
> 

![image.png](/defensive-blog/assets/img/blue-team/67fcf8072f46.png)

Stay curious, keep exploring, and enjoy the learning process. And happy embekk - mona