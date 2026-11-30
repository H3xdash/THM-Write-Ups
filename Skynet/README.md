# H3xdash: TryHackMe Skynet Write-Up

**Vernita Barker (H3xdash)** — March 4, 2025

[Originally published on Medium](https://medium.com/@vernitabarker/h3xdash-tryhackme-skynet-write-up-d19c38dcf81d) | [TryHackMe Skynet](https://tryhackme.com/room/skynet)

> This walkthrough is for the authorized TryHackMe CTF environment. Images are linked to the original Medium image CDN.

Greetings T-800 Model 101. You have been sent back by John Connor to stop the creation of Skynet in it’s early development.

We are going to take a dive into TryHackMe’s Terminator themed CTF, Skynet. This is an easy difficulty room, perfect for beginners and new learners!

## Enumeration

First step we are going to take is running nmap against the provided IP address to the VM.

```bash
nmap -sC -sV [MACHINE_IP]
```

Since we aren’t worried about stealth in this room, option -sC will cause nmap to run a set of default (and intrusive) enumeration scripts. This can show us user accounts, certificate information and security modes. Additionally, option -sV will provide us with the versions of all the services running on the open ports.

![Nmap scan](https://miro.medium.com/v2/resize:fit:1400/1*XPvWb-ujf58NI0UqlPomrA.png)

*Much wow, much info.*

Now what we can ascertain after the scan is that there is an email service (POP3 at port 110 and IMAP at port 143), a Samba(SMB) share at 139/445 and an Apache webserver at port 80. Of course, we have SSH at port 22. Note that all these services are running off a Linux distribution (ubuntu). Following the script scan section of our results, we can see that the SMB share has message signing off and a user authentication mode. That can be our little weak point of entry. Let’s dig into that SMB share further by running enum4linux, a handy netbios/SMB enum tool.

```bash
enum4linux [MACHINE_IP]
```

![Enumeration](https://miro.medium.com/v2/resize:fit:1400/1*LzM6w2-ZCPfiI8PKqn34UA.png)

*Say “Miles Dyson” three times fast.*

Sweet, enum4linux pulled a user account, milesdyson the creator of Skylink. It also showed what shares are on the SMB and attempted to map them. Let’s switch to a quick smbmap scan.

```bash
smbmap -H [MACHINE_IP]
```

![SMB map](https://miro.medium.com/v2/resize:fit:1400/1*bG-rKu4KZFWp7f6Uoavefw.png)

*If you are having issues with this tool, make sure it’s updated.*

The anonymous share is read only, so let’s run smbclient and take a peek at what is there.

```bash
smbclient //[MACHINE_IP]/anonymous
```

![Anonymous share](https://miro.medium.com/v2/resize:fit:1400/1*_miA1saGDcGVnnkGLGgJPA.png)

Hmm, what is this? Let’s grab that txt file.

```text
get attention.txt
```

![Download attention.txt](https://miro.medium.com/v2/resize:fit:1400/1*Bz_zCrc6BI3NFXQ3Zs5S4w.png)

Now we are going to poke around in the logs directory. Maybe we will find something like credentials, hidden services running, attacker IP’s and possibly changes to the system that made it vulnerable!

```text
cd logs
```

![Logs directory](https://miro.medium.com/v2/resize:fit:1400/1*rBXZHYwd0wlPL654RjMRZQ.png)

Snag log1.txt since it has a size reported.

```text
get log1.txt
```

![Download log](https://miro.medium.com/v2/resize:fit:1400/1*pilcGS50iDw41FV1_aRzzg.png)

Now lets look at attention.txt

```bash
cat attention.txt
```

![Attention file](https://miro.medium.com/v2/resize:fit:1400/1*pH1NSQi61JJMz6thF0c_fA.png)

Interesting, there has a been a crash causing a password change. Hopefully we can find a system generated password or maybe be able to use default creds such as admin:password. Now look at log1.txt

```bash
cat log1.txt
```

Ooooh. Do you see what I see? This looks like a list of passwords. Keep this in our back pocket until we can find a use for it. Let’s pivot to our web browser and see what is on the webserver.

![Webserver](https://miro.medium.com/v2/resize:fit:1400/1*VS0qVLJycgJjAUe-hBfnKA.png)

*o rly?*

## Web enumeration

It looks like Skynet is in its infancy (thank goodness). Seems to be a static website that acts like a search engine. It’s time to break out a directory brute forcer like gobuster.

```bash
gobuster dir -u [MACHINE_IP] -w Path/To/Wordlist
```

![Gobuster](https://miro.medium.com/v2/resize:fit:1400/1*PiHjNPrG7IFRRWHrQbRIDw.png)

*SQUIRREL!*

After visiting all the directories, only one will bring you to a page that doesn’t require admin privileges.

![SquirrelMail](https://miro.medium.com/v2/resize:fit:1400/1*WAGh-iofhZQcGOwUHYlcrg.png)

*SQUIRRRRRREEEEEELLLL*

Cute little email server. We know “milesdyson” is a user account for skynet, I bet it’s his email account too. Remember log1.txt file that was a suspicious wordlist? Time to break it out! To BurpSuite we go!

BurpSuite is an amazing web application security tool created by portswigger. If you have never ran this tool before please visit the documentation page of portswigger’s website [here](https://portswigger.net/burp/documentation).

First you are going to navigate to the “Proxy” tab of burp, and open browser. Then you are going to put the address to the SquirrelMail site in the browser and navigate to the page. Remember that the proxy will catch every frame of the request so you will have to forward it manually. Next type in Miles’ user account, milesdyson. Go ahead and type any password and then attempt to login. Catch the post http request on the Burp Proxy.

![Burp Proxy](https://miro.medium.com/v2/resize:fit:1400/1*1Kc8xrJbYqd0TBWEg1eUSA.png)

*Tsk, Tsk. Plaintext creds.*

Send this request to Burp’s “Intruder” tab. In the request box, remove your random password you entered and add the target positions. Since we are only targeting one position with one payload, we will use the Sniper Attack. On the Payloads side, load the wordlist found in the log1.txt file we snagged. You don’t have to worry about adding in any other rules for how the payload is processed. Run the attack.

![Intruder](https://miro.medium.com/v2/resize:fit:1400/1*xc17qeccTKYEnsl3gcNk5g.png)

Your results will look something like what’s down below. If you filter by “Length” you'll notice that one password has a smaller number than the rest as well as a redirect to a found webpage.

![Results](https://miro.medium.com/v2/resize:fit:1400/1*yjtHrnV7qe164JiCMTJtTg.png)

Check out the response.

![Response](https://miro.medium.com/v2/resize:fit:1400/1*BkFqgpYNwQsc5CuZz1L0xA.png)

*DING!*

Awesome, we have a winner and the answer to our first flag. Go ahead and login in to poke around.

![Mailbox](https://miro.medium.com/v2/resize:fit:1400/1*VGgHlstasVfcznf9fqigww.png)

After looking at the emails, we were provided with a password for Miles’ SMB account! There is a funny AI reference in the other emails for those fellow deep tech nerds. Let’s now use smbclient to log in as Miles to his personal share.

```bash
smbclient //[MACHINE_IP]/milesdyson/ -U milesdyson
```

![Personal share](https://miro.medium.com/v2/resize:fit:1400/1*iHJgS3l-j4aBKbGpBymp8Q.png)

A bunch of pdf’s and a notes directory. Let’s look further.

![Notes](https://miro.medium.com/v2/resize:fit:1400/1*DDU1WChegFLCQsdHRTYa6A.png)

*I’d actually like to look at some of these.*

The only item we can grab for ourselves is the important.txt file.

```text
get important.txt
cat important.txt
```

![Important file](https://miro.medium.com/v2/resize:fit:1400/1*uMVR5xxn017ccWOdQRyNog.png)

Oh nice! Now we have flag number two! Let’s navigate to that hidden directory and see what we find.

![Hidden directory](https://miro.medium.com/v2/resize:fit:1400/1*gj2k5VCkGC0WR9MMk75DvA.png)

*R.I.P. Miles*

Another static page. I wonder why he’s working on it in the past tense. Maybe there is another directory linked to this, break out gobuster again. This time add the hidden directory to the IP address.

```bash
gobuster dir [MACHINE_IP]/[DIRECTORY] -w /Path/To/Wordlist
```

![Directory scan](https://miro.medium.com/v2/resize:fit:1400/1*WteNUNU5eu9R71AnyOuRJw.png)

Ahh yes. An administrator directory. Go to it.

![Administrator directory](https://miro.medium.com/v2/resize:fit:1400/1*7fjk7imGk_r9Cw_cSv19Vw.png)

Cuppa CMS huh? Let’s investigate what it is, how it works, and if it’s exploitable! Research is a vital component to penetration testing! Use those google chops.

![Exploit research](https://miro.medium.com/v2/resize:fit:1400/1*77QvuOkvH9yqkt7OsC-lcg.png)

*Good Ole exploit.db*

Cuppa CMS, is in fact, vulnerable and the exploit is provided for us. Now snag that third flag!

## Initial access and privilege escalation

The original walkthrough continues with the Cuppa CMS file inclusion vulnerability, a PHP reverse shell in the lab, and privilege escalation through a wildcard in the scheduled backup script. See the [original article](https://medium.com/@vernitabarker/h3xdash-tryhackme-skynet-write-up-d19c38dcf81d) for the original commands and commentary in these sections.

![Lab screenshot 24](https://miro.medium.com/v2/resize:fit:1400/1*5E6zHkuIHHOcLQVXQOUAxA.png)

![Lab screenshot 25](https://miro.medium.com/v2/resize:fit:1400/1*lIyXCwAJTctRPqWNCNKFlA.png)

![Lab screenshot 26](https://miro.medium.com/v2/resize:fit:1400/1*K7b9Esb1vu6fqKsBh-Dq8g.png)

![Lab screenshot 27](https://miro.medium.com/v2/resize:fit:1400/1*f8YtpsKh0UpLvXDmvsCUUw.png)

![Lab screenshot 28](https://miro.medium.com/v2/resize:fit:1400/1*aZMWVQ47R4n_g4iL-D0w_A.png)

![Lab screenshot 29](https://miro.medium.com/v2/resize:fit:1400/1*DZOj4RkAcHBsISbuhL5LNw.png)

![Lab screenshot 30](https://miro.medium.com/v2/resize:fit:1400/1*DxWaZk7mw9iPiciYP-ohdg.png)

You did it! You stopped Skynet! Don’t worry, we will be back.

Overall, this was a fun room to do on TryHackMe. It gives you a good bit of hands on practice with several tools as well as learning to research different possible avenues of gaining access. It shows how something such as a simple misconfiguration or an outdated CMS can endanger someone's data.

Visit TryHackMe here: https://tryhackme.com/
