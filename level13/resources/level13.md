## 🧩 Solution

### 1️⃣ Inspect the home directory

List the files:

```bash id="l13a1"
ls -l
```

Output:

```id="l13a2"
-rwsr-sr-x 1 flag13 level13 7303 Aug 30  2015 level13
```

The file `level13` is a **SUID binary** owned by `flag13`.


### 2️⃣ Run the binary

Execute it normally:

```bash id="l13a3"
./level13
```

Output:

```id="l13a4"
UID 2013 started us but we we expect 4242
```

Explanation:

* Your current UID is `2013`
* The program expects UID `4242`
* In hexadecimal, `4242 = 0x1092`

The program checks your UID before proceeding.


### 3️⃣ Analyze the binary in GDB

Open the binary in GDB:

```bash id="l13a5"
gdb level13
```

Disassemble the `main` function:

```gdb id="l13a6"
disas main
```

You will find something similar to:

```asm id="l13a7"
0x08048595 <+9>:   call   0x8048380 <getuid@plt>
0x0804859a <+14>:  cmp    $0x1092,%eax
0x0804859f <+19>:  je     0x80485cb <main+63>
```

### 🔎 What is happening?

* `getuid()` is called
* The result is stored in `eax`
* The value is compared against `0x1092` (4242)
* Execution continues only if they match

If the comparison fails, the program exits.


### 4️⃣ Bypass the UID check

We can modify the register value during execution.

Set a breakpoint **after** the `getuid()` call and **before** the comparison:

```gdb id="l13a8"
break *0x0804859a
```

Run the program:

```gdb id="l13a9"
run
```

When the breakpoint is hit, overwrite the `eax` register:

```gdb id="l13a10"
set $eax = 0x1092
continue
```

Now the comparison succeeds.


### 5️⃣ Retrieve the token

The program proceeds and prints:

```id="l13a11"
your token is <flag_token>
```