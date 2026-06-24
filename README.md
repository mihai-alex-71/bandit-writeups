# OverTheWire: Bandit (Levels 0-12)

This repository contains my writeups and commands used to solve the early levels of the [OverTheWire Bandit wargame](https://overthewire.org/wargames/bandit/).

## Level 0

To connect to the site using SSH, you need to specify the port (`2220`), the username (`bandit0`), and the address.

Bash

```
ssh -p 2220 bandit0@bandit.labs.overthewire.org
```

_Note: When you are prompted for the password, the characters won't show up on screen as you type. This is normal Linux security behavior!_

## Level 0 -> 1

Use `ls` to see the files in your current working directory. To read the contents of the file named `readme`, use the `cat` command.

Bash

```
cat readme
```

## Level 1 -> 2

The file is named `-`. If you just type `cat -`, the terminal thinks you are passing an argument. To read it, you must specify the path to the file using `./`.

Bash

```
cat ./-
```

## Level 2 -> 3

The file name contains spaces. To read it, you can enclose the filename in quotes so the terminal reads it as a single string.

Bash

```
cat "spaces in this filename"
```

## Level 3 -> 4

The password is in a hidden file inside the `inhere` directory. First, change directories into `inhere`, then use `ls -la` to view all files (including hidden ones that start with a dot). Finally, read the file.

Bash

```
cd inhere
ls -la
cat .hidden
```

## Level 4 -> 5

The password is in the only human-readable file in the `inhere` directory. First, move into the directory, then use the `file` command with a wildcard `*` to check the file types of everything inside.

Bash

```
cd inhere
file ./*
cat ./-file07  # Replace 07 with whichever file is labeled 'ASCII text'
```

## Level 5 -> 6

We need to search under the `inhere` directory for a file with specific properties: human-readable (`-type f` for a regular file), exactly 1033 bytes in size (`-size 1033c`), and not executable (`! -executable`).

Bash

```
find . -type f -size 1033c ! -executable
```

## Level 6 -> 7

We need to search the entire file system (`/`) for a file owned by user `bandit7`, group `bandit6`, and exactly 33 bytes in size. We add `2>/dev/null` to the end of the command to suppress all the "Permission denied" errors and only see the result we want.

Bash

```
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

## Level 7 -> 8

The password is next to the word "millionth" inside `data.txt`. We can use `grep` to pull out the exact line containing that specific string.

Bash

```
grep "millionth" data.txt
```

## Level 8 -> 9

The password is the only line of text that occurs exactly once. We pipe the data into `sort` to alphabetize it, and then pipe that into `uniq -u` to only output the unique lines.

Bash

```
sort data.txt | uniq -u
```

## Level 9 -> 10

The password is in `data.txt` alongside a few "=" characters. Since it's a binary file, we use `strings` to extract the readable text, and then use `grep` to find the lines with the "=" sign.

Bash

```
strings data.txt | grep "="
```

## Level 10 -> 11

The data is encoded in base64. We use the `base64` command with the `-d` (decode) flag to read it.

Bash

```
base64 -d data.txt
```

## Level 11 -> 12

The data has been encrypted using ROT13 (a simple letter substitution cipher that replaces a letter with the 13th letter after it). We can use the `tr` (translate) command to shift the alphabet back 13 positions to reveal the password.

Bash

```
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

## Level 12 -> 13

The password for this level is stored in `data.txt`, which is a hexdump of a file that has been repeatedly compressed. Since the home directory is read-only, we use `mktemp -d` to create a temporary directory under `/tmp`, copy the file there, and use `xxd -r` to reverse the hexdump back into raw binary data. The `>` operator is used to redirect this output and save it into a new file instead of printing it to the screen.

Bash

```
mktemp -d
cd /tmp/tmp.OdtPpascRJ  # Replace with your generated directory name
cp ~/data.txt .
xxd -r data.txt > new
```

To solve the level, repeatedly check the file type using the `file` command and use the corresponding extraction method depending on how it was archived:

Bash

```
# Check the file type first
file new

# If it is a Gzip archive:
mv new new.gz
gzip -d new.gz

# If it is a Bzip2 archive:
mv new new.bz2
bzip2 -d new.bz2

# If it is a Tar archive:
mv new new.tar
tar -xf new.tar
```

Repeat this process until the `file` command reveals the file is **ASCII text**, then read it to get the password:

Bash

```
cat data
```

## Level 13 -> 14

The password for the next level is stored in `/etc/bandit_pass/bandit14` and can only be read by user `bandit14`. We are given a private SSH key (`sshkey.private`) in our home directory. Because OverTheWire blocks connections via `localhost` from inside the server, and manual copy-pasting can corrupt the key data, the best approach is to use `scp` (Secure Copy Protocol) to download the key directly to our local machine.

From your local machine's terminal, download the private key file directly into your working directory (note the capital `-P` for the port in scp):

Bash

```
scp -P 2220 bandit13@bandit.labs.overthewire.org:~/sshkey.private ./bandit14.key
```

Once downloaded, restrict the file permissions using `chmod 600` so the SSH client accepts it:

Bash

```
chmod 600 bandit14.key
```

Now, connect to the level 14 server using the safely transferred private key:

Bash

```
ssh -i bandit14.key bandit14@bandit.labs.overthewire.org -p 2220
```

Once successfully logged into the next level as `bandit14`, read the password file:

Bash

```
cat /etc/bandit_pass/bandit14
```

## Level 14 -> 15

The password for the next level can be retrieved by submitting the password of the current level (`bandit14`) to port 30000 on `localhost`. Since port 30000 is a raw network socket and not an SSH server, we cannot use the `ssh` command. Instead, we use `nc` (netcat) to establish a raw connection.

First, retrieve and copy the password of the current level:

Bash

```
cat /etc/bandit_pass/bandit14
```

Next, use netcat to connect to port 30000 on localhost:

Bash

```
nc localhost 30000
```

Paste the copied password and press **Enter**. The server will verify it and print the password for Level 15.


## Level 15 -> 16

The password for the next level can be retrieved by submitting the password of the current level (`bandit15`) to port 30001 on `localhost`.

Unlike the previous level, this port requires a secure **SSL/TLS** encryption. If we try to use regular `nc` (netcat), the server will drop the connection because it expects an encrypted handshake, not plain text. To solve this, we use the `openssl` command.

- **`openssl`**: The built-in Linux toolbox for cryptography and secure connections.
    
- **`s_client`**: A specific tool inside that toolbox (SSL/TLS Client). It acts like a raw, terminal-based web browser that handles the complex math needed to establish a secure, encrypted tunnel with the server.
    
- **`-connect localhost:30001`**: Tells the client exactly which address and port to target.
    

First, retrieve and copy the password for the current level:

Bash

```
cat /etc/bandit_pass/bandit15
```

Next, establish the secure SSL/TLS connection to port 30001:

Bash

```
openssl s_client -connect localhost:30001
```

Once the command runs, the terminal will print a large block of text showing the SSL certificate and handshake details. Wait for it to finish and drop you into a prompt. Paste the copied password and press **Enter**. The server will verify it and return the password for Level 16.



## Level 16 -> 17

The credentials for the next level are hidden behind a port in the range `31000` to `32000` on `localhost`. We need to find which ports are open, determine which ones speak SSL/TLS encryption, and submit our current password to get the private SSH key for Level 17.

First, we use `nmap` to scan the specified range. The `-p` flag defines the port range, and the `-sV` flag determines the service/version info, which tells us exactly which ports speak SSL:

Bash

```
nmap -p 31000-32000 -sV localhost
```

The scan reveals that port `31790` is open and running SSL. However, the password for `bandit16` starts with the letter **k**. If we try to paste it manually inside an interactive `openssl s_client` session, OpenSSL will mistake the `k` for a built-in keyboard shortcut and trigger a `KEYUPDATE` signal instead of sending it to the server.

To bypass this shortcut issue and completely avoid manual copy-paste errors, we run the command from our local machine (Kali). We use `echo` to cleanly pipe the password into the encrypted connection and use the `>` operator to redirect the incoming private key directly into a local file on our laptop:

Bash

```
# Run this from your local machine's Documents folder
ssh bandit16@bandit.labs.overthewire.org -p 2220 'echo "kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx" | openssl s_client -connect localhost:31790 -quiet' > bandit17.key
```

Now that the private RSA key is safely saved on our local machine, modify its file permissions using `chmod 600` so the SSH client accepts it, and connect to Level 17:

Bash

```
chmod 600 bandit17.key
ssh -i bandit17.key bandit17@bandit.labs.overthewire.org -p 2220
```


## Level 17 -> 18

The home directory contains two files: `passwords.old` and `passwords.new`. The password for the next level is the only line that has been changed between these two files and is located inside `passwords.new`.

To find the differences between two text files efficiently without reading through them line by line, we use the `diff` command.

Bash

```
diff passwords.old passwords.new
```

### Understanding the Output:

The `diff` command compares the files line by line and marks the differences using directional symbols:

- Lines prefixed with `<` indicate text that exists only in the first file (`passwords.old`).
    
- Lines prefixed with `>` indicate text that exists only in the second file (`passwords.new`).
    

The output will show the old line and the newly modified line. The string next to the **`>`** symbol is the updated content inside `passwords.new`, which serves as the password for Level 18.



## Level 18 -> 19

The password for the next level is stored in a file named `readme` in the home directory. However, someone has modified the user's `.bashrc` file to automatically log out any incoming SSH sessions immediately upon login, displaying a "Byebye!" message.

To bypass this automatic logout mechanic, we can take advantage of SSH's remote command execution capabilities. Instead of spawning an interactive Bash terminal, we append the specific command we want to run right at the end of our SSH string.

Bash

```
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
```

Alternatively, we can force a pseudo-terminal allocation using the `-t` flag and request a basic standard shell (`/bin/sh`) which does not parse or execute the corrupted `.bashrc` script:

Bash

```
ssh bandit18@bandit.labs.overthewire.org -p 2220 -t /bin/sh
```

Once inside this alternative shell environment, read the file normally:

Bash

```
cat readme
```



## Level 19 -> 20

To gain access to the next level, we must utilize a special binary in the home directory named `bandit20-do`. This file has the **SETUID (Set User ID)** permission bit enabled.

### The Core Concept: SETUID

In Linux, when you execute a program, it normally runs with _your_ user privileges. However, when a binary has the **SETUID** bit set, it temporarily escalates the executing user's privileges to match those of the file's **owner**.

In this level, the `bandit20-do` file is owned by `bandit20`. By executing this binary, any command we pass to it runs with the security clearance of `bandit20`, allowing us to read files that `bandit19` normally cannot access.

### Step-by-Step Solution

1. **Inspect the File Permissions:** List the contents of the home directory to examine the binary:
    
    Bash
    
    ```
    ls -la
    ```
    
    _Output note:_ Notice the permissions read `-rwsr-xr-x`. The **`s`** in the owner's execution slot signifies that the SETUID bit is active and dangerous if misconfigured.
    
2. **Check the Binary Usage:** Execute the binary without any arguments to understand how it processes inputs:
    
    Bash
    
    ```
    ./bandit20-do
    ```
    
    _Output:_ `Run this program with the command you wish to execute as bandit20. Example: ./bandit20-do id`
    
3. **Read the Restricted Password File:** Pass the `cat` command through the binary to read the Level 20 password file. The binary executes `cat` as `bandit20`, bypassing our current user restrictions:
    
    Bash
    
    ```
    ./bandit20-do cat /etc/bandit_pass/bandit20
    ```



## Level 20 -> 21

The password for the next level can be retrieved using a SETUID binary named `suconnect` in the home directory. This binary connects to a local port we specify, reads a line of text, and if it matches the current level's password, it transmits the password for the next level. Because we only have one terminal window, we cannot actively run a server to listen for this connection and execute the binary at the same time.

To bypass this limitation, we take advantage of Unix job control using the ampersand (`&`) operator. Appending `&` to a command forces it to run in the background. This allows us to pipe the current password into a Netcat listener and push it to the background, immediately freeing up our terminal prompt so we can execute the binary.

Bash

```
echo "<password_from_level_20>" | nc -l -p 4444 &
```

Once the background listener is active and holding the password, we execute the SETUID binary and tell it to connect to that same port.

Bash

```
./suconnect 4444
```

Alternatively, instead of manually copying and pasting the password, we can use command substitution to read the file directly into the background listener before running the binary:

Bash

```
cat /etc/bandit_pass/bandit20 | nc -l -p 4444 &
```

Once the listener is running in the background, execute the binary normally to receive the password for the next level:

Bash

```
./suconnect 4444
```











