## 🧩 Solution

### 1️⃣ Identify the password hash for `flag01`

The password hash is stored in `/etc/passwd`. Display the file:

```bash
cat /etc/passwd
```

Find the entry for `flag01`:

```
flag01:42hDRfypTqqnw:3001:3001::/home/flag/flag01:/bin/bash
```

The second field (`42hDRfypTqqnw`) represents the hashed password.


### 2️⃣ Save the hash to a file

Create a file in `username:hash` format for cracking:

```bash
echo 'flag01:42hDRfypTqqnw' > hash.txt
```


### 3️⃣ Crack the hash with John the Ripper

Use a wordlist (for example, `rockyou.txt`) to attempt cracking:

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```

Allow John some time to process the hash.


### 4️⃣ Display the cracked password

After cracking completes, reveal the result:

```bash
john --show hash.txt
```

Example output:

```
flag01:abcdef:3001:3001::/home/flag/flag01:/bin/bash
```

So, the recovered password is:

```
abcdef
```


### 5️⃣ Switch to `flag01` and retrieve the flag

Switch users:

```bash
su flag01
```

Enter the cracked password when prompted.

Finally, run:

```bash
getflag
```

🎉 You should now receive the `flag01` token.
