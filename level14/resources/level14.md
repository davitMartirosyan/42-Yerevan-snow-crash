## 🧩 Solution

### 1️⃣ Understand the objective

You are logged in as `level14`, but `/bin/getflag` only returns the token if your UID matches `flag14`.

Check the UID of `flag14`:

```bash id="l14a1"
cat /etc/passwd | grep flag14
```

Output:

```id="l14a2"
flag14:x:3014:3014::/home/flag/flag14:/bin/bash
```

So the binary expects **UID 3014**.


### 2️⃣ Open `/bin/getflag` in GDB

```bash id="l14a3"
gdb /bin/getflag
```


### 3️⃣ Locate the anti-debugging check

Disassemble `main()`:

```gdb id="l14a4"
disas main
```

Early in the function, you’ll find:

```asm id="l14a5"
0x08048989 <+67>:	call   0x8048540 <ptrace@plt>
0x0804898e <+72>:	test   %eax,%eax
0x08048990 <+74>:	jns    0x80489a8 <main+98>
0x08048992 <+76>:	movl   $0x8048fa8,(%esp)
0x08048999 <+83>:	call   0x80484e0 <puts@plt>
```

### 🔎 What is happening?

* The program calls `ptrace()`
* If a debugger is detected, `ptrace()` returns `-1`
* The program exits if debugging is detected


### 4️⃣ Bypass the anti-debugging check

Set a breakpoint before the test instruction:

```gdb id="l14a6"
break *0x0804898e
```

Run the program:

```gdb id="l14a7"
run
```

When the breakpoint hits:

```gdb id="l14a8"
print $eax
set $eax = 0
continue
```

This tricks the binary into believing no debugger is attached.


### 5️⃣ Locate the UID check

Continue disassembling until you find the UID comparison:

```asm id="l14a9"
0x08048afd <+439>:	call   0x80484b0 <getuid@plt>
0x08048b0a <+452>:	cmp    $0xbc6,%eax      # 0xbc6 = 3014
0x08048bbb <+629>:	je     0x8048de5
```

Here:

* `getuid()` retrieves your real UID
* The program compares it with **3014**
* Execution continues only if they match


### 6️⃣ Bypass the UID check

Set a breakpoint before the comparison:

```gdb id="l14a10"
break *0x08048b0a
```

Run again:

```gdb id="l14a11"
run
```

First breakpoint (anti-debug):

```gdb id="l14a12"
set $eax = 0
continue
```

Second breakpoint (UID check):

```gdb id="l14a13"
print $eax        # Likely 2014 (your real UID)
set $eax = 3014   # Spoof UID to match flag14
continue
```


### 7️⃣ Retrieve the flag

The program now believes you are `flag14` and prints:

```id="l14a14"
Check flag. Here is your token : <flag_token>
```

🎉 You have successfully bypassed:

* The anti-debugging mechanism
* The UID verification check

And retrieved the **flag14 token**.
