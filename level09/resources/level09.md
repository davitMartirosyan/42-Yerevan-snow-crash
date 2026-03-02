## 🧩 Solution

### 1️⃣ Inspect files and permissions

Start by listing the directory contents:

```bash
ls -l
```

You should see:

```
-rwsr-sr-x 1 flag09 level09 7640 Feb 15  2026 level09
----r--r-- 1 flag09 level09   26 Feb 15  2026 token
```

Observations:

* `level09` is a **SUID binary** owned by `flag09`
* The `token` file is readable only by `flag09`
* Because of the **SUID bit**, the binary runs with `flag09` privileges and can access the protected file


### 2️⃣ Execute the binary

Run it without arguments:

```bash
./level09
```

Output:

```
You need to provied only one arg.
```

Now pass the `token` file as an argument:

```bash
./level09 token
```

Output:

```
tpmhr
```

The output is clearly incomplete or transformed. That means the program is processing the file content before printing it.


### 3️⃣ Analyze the token file

Transfer the file to your host for easier inspection:

```bash
scp -P 4242 level09@<vm-ip>:~/token .
chmod 644 token
```

Inspect the raw bytes:

```bash
hexdump -C token
```

Example output:

```
00000000  66 34 6b 6d 6d 36 70 7c  3d 82 7f 70 82 6e 83 82  |f4kmm6p|=..p.n..|
00000010  44 42 83 44 75 7b 7f 8c  89 0a                    |DB.Du{....|
```

Important note:

* The last byte `0x0a` is just a **newline character**
* It is not part of the encrypted data


### 4️⃣ Reverse the encryption logic

From Ghidra analysis of `level09`, the program:

* Iterates over each byte
* Subtracts the byte index from the value
* If the result becomes negative, it adds `127` to wrap around

We can replicate this logic in Python:

```python
token = [0x66, 0x34, 0x6b, 0x6d, 0x6d, 0x36, 0x70, 0x7c,
         0x3d, 0x82, 0x7f, 0x70, 0x82, 0x6e, 0x83, 0x82,
         0x44, 0x42, 0x83, 0x44, 0x75, 0x7b, 0x7f, 0x8c,
         0x89]

decrypted = ""

for i in range(len(token)):
    value = token[i] - i
    if value < 0:
        value += 127
    decrypted += chr(value)

print(decrypted)
```

Output:

```
f3iji1ju5yuevaus41q1afiuq
```

This is the decrypted token.


### 5️⃣ Switch to `flag09` and retrieve the flag

Back in the VM:

```bash
su flag09
```

Enter the decrypted password:

```
f3iji1ju5yuevaus41q1afiuq
```

Then execute:

```bash
getflag
```

Output:

```
Check flag. Here is your token : <flag_token>
```