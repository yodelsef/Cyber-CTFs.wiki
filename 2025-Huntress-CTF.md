⚠️Please note this Wiki contains spoilers for the 2025 Huntress CTF⚠️

# Day 1
## Spam Test
For this challenge, we Google what the **Generic Test for Unsolicited Bulk Email** (GTUBE) string is. The string is:
```
XJSC4JDBQADN1.NSBN32IDNENGTUBE-STANDARD-ANTI-UBE-TEST-EMAILC.34X
```

>✏️ This string is used to test anti-spam email filters, and can be placed in email bodies to trigger the protection mechanisms.

### Solution
For the flag, you need to take the MD5 hash of the GTUBE string and wrap it in `flag{}`. I used [CyberChef](https://cyberchef.org/#recipe=MD5()&input=WEpTQzRKREJRQUROMS5OU0JOMzJJRE5FTkdUVUJFLVNUQU5EQVJELUFOVEktVUJFLVRFU1QtRU1BSUxDLjM0WA)

## Cover All Your Bases
For each of these questions, you are provided with data and it is your goal to figure out which base was used to encode it. 

1. Binary (Base2)
    1. Uses `0` and `1`
2. Octal (Base8)
    1. Uses digits `0-7` and is used for file permissions in Linux
3. Decimal (Base10)
    1. Uses `0-9`
4. Hexadecimal (Base16)
    1. Uses `0-9a-f`
5. Base32
    1. Uses `A-Z2-7` and is used in Google Authenticator keys. The giveaway for this one was the padding at the end of the data  "====".
6. Base45
    1. Uses `0-9A-Z $%*+\-./:` (includes space). It was used for digital COVID passports in the EU.
7. Base64
    1. Uses `A-Za-z0-9+/=` and the giveaway is the padding "=="
8. Base85
    1. The Adobe/Ascii85 variant usually starts with <~ and ends with ~>. The RFC 1924 variant uses a broader alphabet (you may see characters like ~, `, {, or }).
9. Base93
    1. Chris got this one and idk how he did it lol
10. Base65535
    1. Can map to nearly every unicode character. Seeing mixes of weird characters/glyphs can indicate this base.

Used [dcode.fr](https://www.dcode.fr/ascii-code) for questions 1-4. [CyberChef](https://cyberchef.org) can be used for questions 5 - 8. [Something](deadbeef) for question 9. And [better-converter.com](https://www.better-converter.com/Encoders-Decoders/Base65536-Decode) for question 10.



## Just A Little Bit
Given a binary blob, need to find the hidden flag.

### Solution
Threw the data into [CyberChef](https://cyberchef.org/#recipe=From_Binary('Space',7)&input=MTEwMDExMDExMDExMDAxMTAwMDAxMTEwMDExMTExMTEwMTEwMTEwMDEwMTEwMDAxMTAxMTAwMTEwMTEwMDExMTEwMDAxMTAxMTAwMDEwMTEwMTEwMDExMTAwMTExMDAwMDEKMTEwMDEwMTExMDAwMTAxMTAwMTAwMTEwMDExMDAxMTAwMTAxMTAwMTAxMTEwMDEwMTAxMTAwMTEwMTEwMDAxMTEwMDEwMTAxMTAwMTEwMTExMDAwMDExMTAwMTAxMTAxMDEKMTEwMDEwMDAxMTAxMDEwMTExMDAxMDExMDExMDAxMTAxMTAxMTAwMTAwMDExMTAwMTAxMTAwMTExMTAwMTEwMTExMTEwMQ) with the `From Binary` operation. Played with the `Byte Length` and found that a byte length of `7` gave me readable data.

## QRception
We are given a large QR code and need to get the flag out of it. 

Decoding the QR code yields some data that resembles another QR code:
```
[40;37;1m█████████████████████████████████████[0m
[40;37;1m█████████████████████████████████████[0m
[40;37;1m████ ▄▄▄▄▄ █ ██▀▀▀▀▄█▀█▀ █ ▄▄▄▄▄ ████[0m
[40;37;1m████ █   █ █  ▀█ ▀▀ ▄▄█▄▄█ █   █ ████[0m
[40;37;1m████ █▄▄▄█ █▀  █▄▀█▄▀██▀██ █▄▄▄█ ████[0m
[40;37;1m████▄▄▄▄▄▄▄█▄█ ▀▄█ ▀ ▀▄█ █▄▄▄▄▄▄▄████[0m
[40;37;1m████▄▄▀▀ ▄▄█▀█▄█▄▄  ▄▄▀▄▄▀▀▄▀▄ ▄ ████[0m
[40;37;1m████▀ ▀▄██▄   ▄█▀▄█▄▄▀▄▀▀▄▄▀█ ▄█ ████[0m
[40;37;1m████ ▄▀▀  ▄▄█▀▀▄▀▄ ▀▄▄▄▄▄▀▀▄▀▀██▀████[0m
[40;37;1m████▀ ▀▀▄▄▄▀▄▄█ ▄ ▄ ▀ █▀█ ▀▄▄ ▄▀ ████[0m
[40;37;1m████ █▄▀▀▄▄▄█▄██▄ ▀ ▄▄▄▄▄▄▀▀▀▄▀▄ ████[0m
[40;37;1m██████  ██▄▀▄▀ █▀█▀▄▀▀ █ ▀▄█▄▄█▀▄████[0m
[40;37;1m████▄▄▄██▄▄▄▀▄ ▄▀▄▄▀▀▄▀▄ ▄▄▄ ▀▀▄▀████[0m
[40;37;1m████ ▄▄▄▄▄ █▀█  ▄ ▄ ▀▀▀▄ █▄█ ▄██▄████[0m
[40;37;1m████ █   █ █▄███▄ ▀▀▀▄▀  ▄▄ ▄█▀▄▀████[0m
[40;37;1m████ █▄▄▄█ █▀▀ █▀█▀ █ ▄▀ ▀█ ███  ████[0m
[40;37;1m████▄▄▄▄▄▄▄█▄██▄█▄▄██▄█▄▄██████▄█████[0m
[40;37;1m█████████████████████████████████████[0m
[40;37;1m█████████████████████████████████████[0m
```

### Solution
The best place to paste this was a Linux terminal. We found that it didn't play nice in Windows/VSCode terminal/notepad. 

Screenshot and decoded that QR code for the flag.

## RFC 9309
This is the first challenge with a box to connect to. Used Kali via OpenVPN to interact with it.

[RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.html) is the RFC that addresses web crawlers enumerating all possible URIs for a website. It establishes `robots.txt` which was supposed to help website owners define what crawlers are allowed to access. But there are no technical controls here that prevent crawling...

### Solution
Run `gobuster` to crawl the website for all URIs:
```
gobuster dir -u http://10.1.27.29 -w /usr/share/wordlists/dirb/common.txt -x php,html,txt -t 50
```
It found a `/flags.txt` URI which contains the flag.

## Verify You Are Human 
### Solution

# Day 2
## OFA 
You are given a web portal and can provide any username/password. Then you are taken to an MFA prompt. The gimmick is that, if you put in a random 6 numbers, a popup appears that gives you the correct code.
___
<img width="618" height="410" alt="image" src="https://github.com/user-attachments/assets/c4298c2e-09e1-4755-8fdb-e59d23363286" />

___

### Solution
Try 6 random numbers to get the real MFA code, then submit it for the flag.

## Spaghetti 
The first flag is ASCII encoded within the temp file payload.


### Solution

# Day 3
## Maximum Sound 
### Solution

## SANDY 
### Solution

# Day 4
## AKIRA 
### Solution

## Snooze 
### Solution

# Day 5
## Sigma Linter 
### Solution

# Day 6
## Emotional 
### Solution

# Day 7
## Trust Me 
### Solution

# Day 8
## Flag Checker 
### Solution

# Day 9
# Day 10
# Day 11
# Day 12
# Day 13
# Day 14
# Day 15
# Day 16
# Day 17
# Day 18
# Day 19
# Day 20
# Day 21
# Day 22
# Day 23
# Day 24
# Day 25
# Day 26
# Day 27
# Day 28
# Day 29
# Day 30
# Day 31

# ALL TOOLS
## Converters
* CyberChef

## Scanning
* gobuster

## WebApp Testing
* BurpSuite
* ZAP