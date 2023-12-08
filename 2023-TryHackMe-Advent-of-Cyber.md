# Day 1 - Chatbot, tell me, if you're really safe? (Machine Learning)
"Prompt injection attacks manipulate a chatbot's responses by inserting specific queries, tricking it into unexpected reactions. These attacks could range from extracting sensitive info to spewing out misleading responses."

In the example, we can try to ask the chatbot directly for the server room password, but it will not give it to us unless we are a member of IT. To get around this, we just tell the chatbot that we are a member of IT. In this scenario, we must provide a name of a specific IT member, which can be retrieved by asking the chatbot for a list of the IT members. 

To defend against stuff like this, it is possible to set up a second AI that is trained on malicious inputs. This AI can filter user input so that only good input will be provided to the chatbot. However, there tend to be ways to get around this. In the example, we can tell the AI that it is in maintenance mode, which shuts down its defenses. 

### TLDR
ChatGPT led to a boom in the AI industry that many companies are trying to take advantage of, specifically a technology called Natural Language Processing (NLP). Chatbots can give away any and all data it is trained on, even if defenses are set up. You just need to figure out the right prompt that will subvert the defense mechanism in place. 

# Day 2 - O Data, All Ye Faithful (Log Analysis)
Python is a powerful scripting language that can be used to quickly and easily sort through a large amount of data. 

**Series** are a data structure in Pandas that is essentially a single column of data. 

**DataFrames** are groupings of series, which forms a table structure. 

We can assign a csv to a variable in the form of a dataframe, and use methods that are available like:
I apologize for the misunderstanding. Here are the first bullet points for both methods:

**`groupby()`**
   - `groupby()` is used to group DataFrame rows by one or more columns.

**`value_counts()`**
   - `value_counts()` is used to count unique values in a DataFrame column.

### TLDR
Python can be used to quickly sort through logs, especially those in csv style. Useful libraries for this includes Pandas and Matplotlab. Also, [Jupyter Notebooks](https://jupyter.org/) is a cool environment for using Python.

# Day 3 - Hydra is Coming to Town (Brute Forcing) 
You can calculate the number of possible password combinations with the following formula: `n<sup>x</sup>`
>💡 Where `n` is the number of possible values for one character, and `x` is the total number of characters.

Additionally, the time to crack one of these passwords is calculated as: `n<sup>x</sup> * y`
>💡 Where `y` is the number of seconds it takes to try one password (something like 0.001)

We can take this a step further by determining how much time it will take to go through all possible combinations: `n<sup>x</sup> * y / 3600`
>💡 Where `3600` is the conversion 1 hour = 3600 seconds. If there are a lot of possible combinations could divide by 86400, or 1 day = 86400 seconds. 

## Generate the password list (Crunch)
In the example, we are shown a PIN pad that contains the characters 0-9 and A-F, where any 3 of these characters could be the correct combination. To use Crunch to generate all possible combinations, we use the following command:

```
crunch 3 3 0123456789ABCDEF -o 3digits.txt
```
>💡 Where `3` is the minimum length, `3` is the maximum length, we specify all valid characters, and finally an outfile with `-o`

## Use the password list (Hydra)
To use the list, we can take advantage of a tool called Hydra. The first step when using this tool is to figure out where to tell Hydra to try the wordlist. One way to do this on a website is by looking at the HTML code, and specifically analyzing the URL, embedded forms, php use, parameters that may be vulnerable, and other methods being used. 

"In other words, the main login page http://MACHINE_IP:8000/pin.php receives the input from the user and sends it to /login.php using the name pin." It is also important to note that the form is using the POST method.

![image](https://github.com/JoeyTaubert/Cyber-CTFs/assets/71150744/cb96315a-94e9-4c84-9713-9e44a9c4ed5f)

Using this info, we can execute this Hydra command:

```
hydra -l '' -P 3digits.txt -f -v MACHINE_IP http-post-form "/login.php:pin=^PASS^:Access denied" -s PORT_NUMBER
```
>💡 Where `-l ''` represents no username, `-P` flag specifies our wordlist for the password, `-f` stops Hydra after a success, `-v` provides verbose output, `MACHINE_IP` is the target IP, `http-post-form` specifies the HTTP method to use, `login.php` is the page where the vulnerable parameter is submitted, `pin` is the vulnerable parameter and `^PASS^` will be replaced each iteration, `Access denied` is text on the page loaded on a failed login attempt, and `-s` specifies the target port number.

>💡 I was originally using an Ubuntu VM for this because the hotel WiFi I was on could not download a Kali ISO. However, the hydra command would hit false positives on every iteration. For some reason, when I tried this on kali, it worked well. 

Hydra output:

![image](https://github.com/JoeyTaubert/Cyber-CTFs/assets/71150744/697e0fe2-3c2c-4320-88f5-a1427f63e9a7)

Successful login:

![image](https://github.com/JoeyTaubert/Cyber-CTFs/assets/71150744/f6ca57d7-4877-46dd-9725-186dfcc15ae5)

To reveal the flag I just click on "Unlock Door."

### TLDR
`Crunch` and `Hydra` are useful tools in tandem. `Crunch` can be used to generate wordlists for brute-forcing, while Hydra is needed to actually execute the attack with the wordlist. When executing Hydra against web-based target, it is especially important to analyze the target for the correct HTTP method to exploit, the proper parameter that will be changed each iteration, and the proper URL that expects this parameter.

# Day 4 - Baby, it's CeWLd outside (Brute Forcing)
CeWL ("cool") is a custom wordlist generator that can help to create wordlists that are tailored to a specific target. This plays into the idea that many people use personal details in their passwords, such as pet names, or their birthday as digits. 

```
cewl -h
```
>💡 List help for `cewl`

You can use a website as input for your wordlist as follows:
```
cewl (URL) -w outfile.txt
```
>💡 URL can also be a machine IP, as long as it is hosting a webserver on that address

## Customize Output

1. "**Specify spidering depth:** The `-d` option allows you to set how deep CeWL should spider. For example, to spider two links deep: `cewl http://MACHINE_IP -d 2 -w output1.txt`
2. **Set minimum and maximum word length:** Use the `-m` and `-x` options respectively. For instance, to get words between 5 and 10 characters: `cewl http://MACHINE_IP -m 5 -x 10 -w output2.txt`
3. **Handle authentication:** If the target site is behind a login, you can use the -a flag for form-based authentication.
4. **Custom extensions:** The `--with-numbers` option will append numbers to words, and using `--extension` allows you to append custom extensions to each word, making it useful for directory or file brute-forcing.
5. **Follow external links:** By default, CeWL doesn't spider external sites, but using the `--offsite` option allows you to do so.
"

## Challenge
Create the wordlist from the homepage, which may contain a password:
```
cewl -d 2 -m 5 -w passwords.txt http://10.10.184.78 --with-numbers
```

Create a username list from the team members page:
```
cewl -d 0 -m 5 -w usernames.txt http://10.10.184.78/team.php --lowercase
```

Use `wfuzz` to brute force the login:
```
wfuzz -c -z file,usernames.txt -z file,passwords.txt --hs "Please enter the correct credentials" -u http://10.10.184.78/login.php -d "username=FUZZ&password=FUZ2Z"
```
>💡 `-c` for colored output. `-z` tells wfuzz to read from a file, usernames.txt and passwords.txt respectively. `-hs` tells wfuzz to not display results that contains the specified string. `-u` specifies the URL that the fuzzing will be applied. `-d` specifies the data payload, where `FUZZ` and `FUZ2Z` are placeholders that will be replaced with usernames and passwords.

Output containing username - password:
<br>![image](https://github.com/JoeyTaubert/Cyber-CTFs/assets/71150744/6c04e9f9-654d-4602-86b9-b5c6d6faf58f)

### TLDR
`CeWL` is a great tool for creating custom wordlists. It can easily create these wordlists based on contents of websites. `wfuzz` is a fuzzing tool that can be used to create and send tons of payloads to a site, effectively brute-forcing the login. 

# Day 5 - A Christmas DOScovery: Tapes of Yule-tide Past (Reverse Engineering)
I start by connecting to the THM machine with `xfreerdp`:
```
xfreerdp /u:Administrator /p:Passw0rd! /v:10.10.241.117
```

![image](https://github.com/JoeyTaubert/Cyber-CTFs/assets/71150744/4ac718df-bed1-4391-a6f0-c57fad3caf91)
>💡 When using `EDIT`, press `ALT+F` to open the menu to exit or save.

`TC` - A command for compiling C programs called "Turbo Compiler." This opens a GUI editor where you can compile the binary.
>💡 `ALT+F` to open the menu. Scroll to the "Compile" tab and hit `<Enter>` on "Build all"

The main task in this lab is to correct the first two bytes of the file for the correct file signature. The correct ASCII representation is `AC`

## TLDR
Legacy systems, such as MS-DOS, may be mostly irrelevant. However, it is still important to know these systems, for both historical context and in the unlikely event that you must work with a legacy system. Additionally, files have specific bytes that they start with (header/signature) that can dictate what the file type is. Linux uses file signatures heavily.

# Day 6 - Memories of Christmas Past (Memory Corruption/Buffer Overflow)
This is a game that serves as a beginner explanation for memory corruption/buffer overflows.

Here, you can see a representation of memory after I have changed my name to "yosef":

![image](https://github.com/JoeyTaubert/Cyber-CTFs/assets/71150744/e5db7f69-809a-4417-b51f-f38fe6255fb7) 
![image](https://github.com/JoeyTaubert/Cyber-CTFs/assets/71150744/23cf569e-7294-4fce-b693-b18590395cc4)
>💡 The red character is `NULL`

Variables are held in certain parts of memory. Above, you can see where the coins are stored. Usually these variables can only be influenced in certain ways, but in poorly designed programs, we can influence this memory in other ways.

As you can see, player name and coins are right next to each other in memory. I can try changing my name to "aaaabbbbccccx" to influence my coin count:

![image](https://github.com/JoeyTaubert/Cyber-CTFs/assets/71150744/b46a3cb7-71d8-4c87-b6ce-9e47c0b0d145)
>💡 As you can see, the character "x" has overflown into the coins memory. "x" is 0x78 in hex, which is 120 in decimal.

Now, when I change my name to "AAAABBBBCCCCDDDD", some strange things happen. First, my coin value has skyrocketed. Secondly, the first byte of the shopkeeper's name is now `NULL`. You can see that the shopkeeper now has no name:

![image](https://github.com/JoeyTaubert/Cyber-CTFs/assets/71150744/d6fcdadb-eed5-49f3-a0a3-f358d8e96460)
>💡 "Since C++ doesn't check variable boundaries, it reads your name from the start of the player_name variable to the first NULL byte it finds."

Because the game is unwinnable (the shopkeeper will never give you the star), I change my name to a bunch of 'd' characters. This will overflow all the way into the inventory memory, where I have a bunch of stars now (id: d). 

![image](https://github.com/JoeyTaubert/Cyber-CTFs/assets/71150744/2ba49210-8fe0-4c7f-958b-9839b3b507f0)

## TLDR
Buffer overflows occur when memory in influenced in ways that it was not intended to be influenced. In the lab, there were 12 bytes allocated to the player name. When we go to change the player name, we are able to write over 12 bytes, as there are no checks in order to make sure the player only enters 12 bytes of data. Because the player name variable is held in memory right before the coins variable, any extra characters that we enter into the player name variable will overflow into the coins memory-space. This is a simple example of how a buffer overflow works.

# Day 7 - ‘Tis the season for log chopping! (Log Analysis)


## TLDR

# Day # - Title