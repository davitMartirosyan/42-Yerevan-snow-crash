## 🧩 Solution

### 1️⃣ List files in the home directory

First, check the available files:

```bash id="l02a1"
ls -l
```

You should see something like:

```id="l02a2"-r--r-- 1 flag02 level02 8302 Aug 30 2015 level02.pcap
```

The `level02.pcap` file is readable and contains captured network traffic.


### 2️⃣ Transfer the `.pcap` file to your host machine

From your host system, copy the file using `scp`:

```bash id="l02a3"
scp -P 4242 level02@<vm-ip>:~/level02.pcap .
```

Enter the `level02` password when prompted.

(Optional) Ensure the file is readable:

```bash id="l02a4"
chmod +r level02.pcap
```


### 3️⃣ Extract the password from the capture file

#### ✅ Option 1: Using Wireshark (GUI)

Open the file:

```bash id="l02a5"
wireshark level02.pcap
```

Then:

* Right-click on any packet
* Select:

  ```
  Follow → TCP Stream
  ```

Inside the TCP stream, you will see something similar to:

```
Password:
ft_wandr...NDRel.L0L
```


#### ✅ Option 2: Using `tshark` (Terminal)

If you don’t have Wireshark, extract raw payload data with:

```bash id="l02a6"
tshark -Tfields -e data -r level02.pcap > data.txt
```

This command outputs hexadecimal payload data, which can then be analyzed manually.


### 4️⃣ Reconstruct the password

From the packet data, the following ASCII values appear:

```c
0x66  // f
0x74  // t
0x5f  // _
0x77  // w
0x61  // a
0x6e  // n
0x64  // d
0x72  // r
0x7f  // DEL (backspace)
0x7f  // DEL (backspace)
0x7f  // DEL (backspace)
0x4e  // N
0x44  // D
0x52  // R
0x65  // e
0x6c  // l
0x7f  // DEL (backspace)
0x4c  // L
0x30  // 0
0x4c  // L
0x0d  // Carriage Return
```

The `0x7f` bytes represent backspace/delete characters, meaning some letters were removed while typing.

After applying the deletions correctly, the final password becomes:

```
ft_waNDReL0L
```


### 5️⃣ Switch to `flag02` and retrieve the flag

Back in your VM:

```bash id="l02a7"
su flag02
```

Enter the reconstructed password:

```
ft_waNDReL0L
```

Finally, run:

```bash id="l02a8"
getflag
```