# Wonderland

Fall down the rabbit hole and enter wonderland.

## Task 1. Capture the flags

<img src="images/Wonderland_1.png" title="" alt="" width="796"/>

Enter Wonderland and capture the flags.

<img src="images/Wonderland_2.png" title="" alt="" width="238"/>

### Questions

Obtain the flag in user.txt

> 

Escalate your privileges, what is the flag in root.txt?

> 

## Write-Up

### Initial Access

The first thing we should do is scan with nmap:

```
root@ip-10-49-82-20:~# sudo nmap -sS 10.49.175.198 
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-15 07:10 UTC
Nmap scan report for ip-10-49-175-198.ap-south-1.compute.internal (10.49.175.198)
Host is up (0.00042s latency).
Not shown: 998 closed tcp ports (reset)
PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http

Nmap done: 1 IP address (1 host up) scanned in 0.11 seconds
```

<img src="images/Wonderland_3.png" title="" alt="" width="558"/>

```
root@ip-10-49-82-20:~# gobuster dir -u "http://10.49.175.198" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -r

===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://10.49.175.198
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.6
[+] Follow Redirect:         true
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/img                  (Status: 200) [Size: 153]
/r                    (Status: 200) [Size: 258]
/poem                 (Status: 200) [Size: 1565]
Progress: 218275 / 218276 (100.00%)
===============================================================
Finished
===============================================================
```

At /img/ we got:

<img src="images/Wonderland_4.png" title="" alt="" width="576"/>

May be after `/r/`, there's another endpoint, so try gobuster:

```
root@ip-10-49-82-20:~/Downloads# gobuster dir -u "http://10.49.175.198/r" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -r
\
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://10.49.175.198/r
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.6
[+] Follow Redirect:         true
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/a                    (Status: 200) [Size: 264]
Progress: 218275 / 218276 (100.00%)
===============================================================
Finished
===============================================================
```

GOT ITTT

We got `/r/a/`:

```terminal
root@ip-10-49-82-20:~/Downloads# curl -i http://10.49.175.198/r/a/
HTTP/1.1 200 OK
Accept-Ranges: bytes
Content-Length: 264
Content-Type: text/html; charset=utf-8
Last-Modified: Mon, 01 Jun 2020 22:41:34 GMT
Date: Tue, 15 Dec 2026 08:20:45 GMT

<!DOCTYPE html>
<head>
    <title>Follow the white rabbit.</title>
    <link rel="stylesheet" type="text/css" href="/main.css">
</head>
<body>
    <h1>Keep Going.</h1>
    <p>"That depends a good deal on where you want to get to," said the Cat.</p>
</body>
```

Based-on challenge's description, I guess `/r/a/b/b/i/t/`

```
root@ip-10-49-82-20:~/Downloads# curl -i http://10.49.175.198/r/a/b/b/i/t/
HTTP/1.1 200 OK
Accept-Ranges: bytes
Content-Length: 782
Content-Type: text/html; charset=utf-8
Last-Modified: Mon, 01 Jun 2020 22:41:05 GMT
Date: Tue, 15 Dec 2026 08:25:41 GMT

<!DOCTYPE html>

<head>
    <title>Enter wonderland</title>
    <link rel="stylesheet" type="text/css" href="/main.css">
</head>

<body>
    <h1>Open the door and enter wonderland</h1>
    <p>"Oh, you’re sure to do that," said the Cat, "if you only walk long enough."</p>
    <p>Alice felt that this could not be denied, so she tried another question. "What sort of people live about here?"
    </p>
    <p>"In that direction,"" the Cat said, waving its right paw round, "lives a Hatter: and in that direction," waving
        the other paw, "lives a March Hare. Visit either you like: they’re both mad."</p>
    <p style="display: none;">alice:HowDothTheLittleCrocodileImproveHisShiningTail</p>
    <img src="/img/alice_door.png" style="height: 50rem;">
```

BINGOOOOOOOO

We found alice password: **HowDothTheLittleCrocodileImproveHisShiningTail**

Let's ssh with this cred:

```
root@ip-10-49-82-20:~/Downloads# ssh alice@10.49.175.198
The authenticity of host '10.49.175.198 (10.49.175.198)' can't be established.
ED25519 key fingerprint is SHA256:Q8PPqQyrfXMAZkq45693yD4CmWAYp5GOINbxYqTRedo.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.49.175.198' (ED25519) to the list of known hosts.
alice@10.49.175.198's password: 
Welcome to Ubuntu 18.04.4 LTS (GNU/Linux 4.15.0-101-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Tue Dec 15 08:29:24 UTC 2026

  System load:  0.02               Processes:           85
  Usage of /:   18.9% of 19.56GB   Users logged in:     0
  Memory usage: 11%                IP address for eth0: 10.49.175.198
  Swap usage:   0%


0 packages can be updated.
0 updates are security updates.


Last login: Mon May 25 16:37:21 2020 from 192.168.170.1
alice@wonderland:~$ ls
root.txt  walrus_and_the_carpenter.py
alice@wonderland:~$ cat root.txt
cat: root.txt: Permission denied
alice@wonderland:~$ ls -la
total 40
drwxr-xr-x 5 alice alice 4096 May 25  2020 .
drwxr-xr-x 6 root  root  4096 May 25  2020 ..
lrwxrwxrwx 1 root  root     9 May 25  2020 .bash_history -> /dev/null
-rw-r--r-- 1 alice alice  220 May 25  2020 .bash_logout
-rw-r--r-- 1 alice alice 3771 May 25  2020 .bashrc
drwx------ 2 alice alice 4096 May 25  2020 .cache
drwx------ 3 alice alice 4096 May 25  2020 .gnupg
drwxrwxr-x 3 alice alice 4096 May 25  2020 .local
-rw-r--r-- 1 alice alice  807 May 25  2020 .profile
-rw------- 1 root  root    66 May 25  2020 root.txt
-rw-r--r-- 1 root  root  3577 May 25  2020 walrus_and_the_carpenter.py
```

### Privelege Escalation


