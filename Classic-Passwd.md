# TryHackMe: Classic Passwd writeup

## Overview

Classic Passwd is a beginner reverse-engineering room on TryHackMe. The task gives you a Linux executable that asks for a username and only prints the flag when the input matches a hardcoded value. I solved it by tracing the program's library calls with `ltrace`, which exposed the expected value as it was passed to `strcmp`.

## Initial recon

The first step was to download the task file, make it executable and see how it behaves with normal input.

```bash
file Challenge.Challenge
chmod +x Challenge.Challenge
./Challenge.Challenge
```

`file` confirms it is a 64-bit Linux ELF binary. Running it shows a prompt asking for a username. Any random input returns:

```
Authentication Error
```

So the program compares the input against a value it already knows. The goal is to find out what that value is.

## Analysis with ltrace

`ltrace` runs a program and logs every call it makes to shared library functions, including the arguments. String comparison functions like `strcmp` are a common weak point, because both strings appear in the trace in plain text.

```bash
ltrace ./Challenge.Challenge
```

After entering a test username (here `test`), the trace showed a call like this:

```
strcmp("test", "<EXPECTED_USERNAME>") = 1
puts("Authentication Error")
```

The first argument is my input. The second is the value the program expects, sitting in memory in plain text at the moment of comparison. Because `strcmp` returned a non-zero value, the strings did not match and the program printed the error.

## Getting the flag

I ran the binary again and entered the value from the `strcmp` call as the username. No password is needed, since the username is the only check.

```
$ ./Challenge.Challenge
Insert your username: <EXPECTED_USERNAME>

Welcome
THM{65235128496}
```

The program accepted the input and printed the flag.

## Takeaways

- **Try dynamic analysis early.** One `ltrace` run solved this without opening a disassembler.
- **Hardcoded secrets aren't hidden.** Even if a secret is built at runtime to avoid showing up in `strings`, it still has to sit in memory as plain text when it gets compared.
- **Library calls leak arguments.** `strcmp`, `strncmp` and `memcmp` are worth watching whenever a binary checks input.
- **Defensive lesson:** authentication should never rely on a secret stored in the client binary. Do the check on a server, or compare hashes instead of plaintext.

Other ways to solve it: open the binary in Ghidra and read the comparison function, or set a breakpoint on `strcmp` in GDB and inspect its arguments.
