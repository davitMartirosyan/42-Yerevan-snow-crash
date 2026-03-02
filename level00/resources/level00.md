## 🧩 Solution

### 1️⃣ Locate the file owned by `flag00`

Run the following command to search the entire filesystem for files owned by the user `flag00`:

```bash
find / -type f -user flag00 2>/dev/null
```


### 2️⃣ Inspect the discovered file

Once the file is found, display its contents:

```bash
cat /usr/sbin/john
```

The output should be:

```
cdiiddwpgswtgt
```

### 3️⃣ Decode the string (ROT11 cipher)

The revealed string is encoded using a ROT11 cipher. Decode it with:

```bash
echo cdiiddwpgswtgt | tr 'a-z' 'l-za-k'
```

Output:

```
nottoohardhere
```

### 4️⃣ Switch user and retrieve the flag

Switch to the `flag00` user:

```bash
su flag00
```

When prompted, enter the decoded password:

```
nottoohardhere
```

Finally, retrieve the flag:

```bash
getflag
```

🎉 You should now receive the `flag00` token.
