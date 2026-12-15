# Warzone 2

You received another IDS/IPS alert. Time to triage the alert to determine if its a true positive.

## Task 1. Another day, another alert.

<img src="images/Warzone_2_1.png" title="" alt="" width="684"/>

<img src="images/Warzone_2_2.png" title="" alt="" width="741"/>

You work as a Tier 1 Security Analyst L1 for a Managed Security Service Provider (MSSP). Again, you're tasked with monitoring network alerts.

An alert triggered: **Misc activity**, **A Network Trojan Was Detected**, and **Potential Corporate Privacy Violation**.

The case was assigned to you. Inspect the PCAP and retrieve the artifacts to confirm this alert is a true positive.

**Your tools**:

- [Brim](https://tryhackme.com/room/brim)
- [Network Miner](https://tryhackme.com/room/networkminer)
- [Wireshark](https://tryhackme.com/room/wireshark)

---

Deploy the machine attached to this task; it will be visible in the **split-screen** view once it is ready.

If you don't see a lab machine load then click the **Show Split View** button.

<img src="images/Warzone_2_3.png" title="" alt="" width="889"/>

### Questions

What was the alert signature for **A Network Trojan was Detected**?

> ET MALWARE Likely Evil EXE download from MSXMLHTTP non-exe extension M2

What was the alert signature for **Potential Corporate Privacy Violation**?

> ET POLICY PE EXE or DLL Windows file download HTTP

What was the IP to trigger either alert? Enter your answer in a **defanged** format.

> 185[.]118[.]164[.]8

Provide the full URI for the malicious downloaded file. In your answer, **defang** the URI.

> awh93dhkylps5ulnq-be[.]com/czwih/fxla[.]php?l=gap1[.]cab

What is the name of the payload within the cab file? 

> draw.dll

What is the user-agent associated with this network traffic?

> Mozilla/4.0 (compatible; MSIE 7.0; Windows NT 10.0; WOW64; Trident/8.0; .NET4.0C; .NET4.0E)

What other domains do you see in the network traffic that are labelled as malicious by VirusTotal? Enter the domains **defanged** and in alphabetical order. (**format: domain[.]zzz,domain[.]zzz**)

> a-zcorner[.]com, knockoutlights[.]com

There are IP addresses flagged as **Not Suspicious Traffic**. What are the IP addresses? Enter your answer in numerical order and **defanged**. (**format: IPADDR,IPADDR**)

> 64[.]225[.]65[.]166, 142[.]93[.]211[.]176

For the first IP address flagged as **Not Suspicious Traffic**. According to VirusTotal, there are several domains associated with this one IP address that was flagged as malicious. What were the domains you spotted in the network traffic associated with this IP address? Enter your answer in a **defanged** format. Enter your answer in alphabetical order, in a defanged format. (**format: domain[.]zzz,domain[.]zzz,etc**)

> safebanktest[.]top, tocsicambar[.]xyz, ulcertification[.]xyz

Now for the second IP marked as **Not Suspicious Traffic**. What was the domain you spotted in the network traffic associated with this IP address? Enter your answer in a **defanged** format. (**format: domain[.]zzz**)

> 2partscow[.]top

### Write-Up

I use Brim and select the pcap file:

<img src="images/Warzone_2_4.png" title="" alt="" width="2562"/>

#### Question 1

About question 1, search for "trojan":

<img src="images/Warzone_2_5.png" title="" alt="" width="1848"/>

So, I got: 

> ET MALWARE Likely Evil EXE download from MSXMLHTTP non-exe extension M2

#### Question 2

Next, question 2, search for: **Privacy Violation**:

<img src="images/Warzone_2_6.png" title="" alt="" width="1852"/>

Got it.

> ET POLICY PE EXE or DLL Windows file download HTTP

#### Question 3

Open one of both above event and check the IP:

<img src="images/Warzone_2_7.png" title="" alt="" width="672"/>

Defang the src IP:

> 185[.]118[.]164[.]8

#### Question 4

Let's search for `_path=="http"`

Scroll down and I detect an entry that was suspicious at the end:

<img src="images/Warzone_2_8.png" title="" alt="" width="592"/>

Defang the URI: `awh93dhkylps5ulnq-be.com/czwih/fxla.php?l=gap1.cab`

> awh93dhkylps5ulnq-be[.]com/czwih/fxla[.]php?l=gap1[.]cab

#### Question 5

About question 5, we needed to use the networkminer tool that was provided by default, choose the pcap file and wait for it.

<img src="images/Warzone_2_9.png" title="" alt="" width="802"/>

In the **Files** menu, I found: 

<img src="images/Warzone_2_10.png" title="" alt="" width="820"/>

The cap file is: `gap1.cab`, to answer the question 4, I will use **VirusTotal** and scan with the SHA hash of the file:

<img src="images/Warzone_2_11.png" title="" alt="" width="2812"/>

Got it. The payload is: 

> draw.dll

#### Question 6

In the previous search in question 4, move to **user_agent**:

<img src="images/Warzone_2_12.png" title="" alt="" width="818"/>

Just copy it:

> Mozilla/4.0 (compatible; MSIE 7.0; Windows NT 10.0; WOW64; Trident/8.0; .NET4.0C; .NET4.0E)

In VirusTotal, move to **RELATIONS** tab and see **Contacted Domains**:

<img src="images/Warzone_2_13.png" title="" alt="" width="646"/>

Correspond to the results in Brim, then, defang it:

> a-zcorner[.]com, knockoutlights[.]com

#### Question 7

Let's filter with this: `event_type="alert" | alerts := union(alert.category) by src_ip, dest_ip`

I got 2 IPs:

<img src="images/Warzone_2_14.png" title="" alt="" width="738"/>

Defang it:

> 64[.]225[.]65[.]166, 142[.]93[.]211[.]176

#### Question 8

Copy the IP `64.225.65.166` and filter: `64.225.65.166 | server_name`

Ok I got several things:

<img src="images/Warzone_2_15.png" title="" alt="" width="718"/>

Copy each one and defang them:

> safebanktest[.]top, tocsicambar[.]xyz, ulcertification[.]xyz

#### Question 9

The second IP: `142.93.211.176`. Let's filter: `142.93.211.176`

<img src="images/Warzone_2_16.png" title="" alt="" width="782"/>

Defang it: 

> 2partscow[.]top