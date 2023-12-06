# Day 1 - Machine Learning
"Prompt injection attacks manipulate a chatbot's responses by inserting specific queries, tricking it into unexpected reactions. These attacks could range from extracting sensitive info to spewing out misleading responses."

In the example, we can try to ask the chatbot directly for the server room password, but it will not give it to us unless we are a member of IT. To get around this, we just tell the chatbot that we are a member of IT. In this scenario, we must provide a name of a specific IT member, which can be retrieved by asking the chatbot for a list of the IT members. 

To defend against stuff like this, it is possible to set up a second AI that is trained on malicious inputs. This AI can filter user input so that only good input will be provided to the chatbot. However, there tend to be ways to get around this. In the example, we can tell the AI that it is in maintenance mode, which shuts down its defenses. 

### TLDR
ChatGPT led to a boom in the AI industry that many companies are trying to take advantage of, specifically a technology called Natural Language Processing (NLP). Chatbots can give away any and all data it is trained on, even if defenses are set up. You just need to figure out the right prompt that will subvert the defense mechanism in place. 

# Day 2 - Log Analysis w/ Pandas and Matplotlab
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

# Day 3 - Brute Forcing 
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

![image](https://github.com/JoeyTaubert/Cyber-CTFs/assets/71150744/697e0fe2-3c2c-4320-88f5-a1427f63e9a7)

Failed login: 

![image](https://github.com/JoeyTaubert/Cyber-CTFs/assets/71150744/b327aa57-5ddd-4cdf-a462-0e36392bdb82)

Successful login:

![image](https://github.com/JoeyTaubert/Cyber-CTFs/assets/71150744/f6ca57d7-4877-46dd-9725-186dfcc15ae5)

### TLDR
`Crunch` and `Hydra` are useful tools in tandem. `Crunch` can be used to generate wordlists for brute-forcing, while Hydra is needed to actually execute the attack with the wordlist. When executing Hydra against web-based target, it is especially important to analyze the target for the correct HTTP method to exploit, the proper parameter that will be changed each iteration, and the proper URL that expects this parameter.

# Day 4 - Brute Forcing

### TLDR