# Compiled (TryHackMe) - Writeup

**Category:** Reverse Engineering
**Difficulty:** Easy
**Tools:** `file`, `strings`, `objdump`, `readelf`

## Overview

The room provides a single binary and nothing else. The goal is to work out the password it expects.

## 1. Recon

```
$ file Compiled
ELF 64-bit LSB pie executable, x86-64, dynamically linked, not stripped
```

- 64-bit Linux ELF, so a normal native binary.
- **Not stripped**, so symbol names like `main` are still present, which makes the disassembly easier to read.

## 2. Running it

```
$ ./Compiled
Password: test
Try again!
```

The program asks for a password and prints `Try again!` on a wrong guess. `strings` also revealed a `Correct!` message, so there are two outcomes to look for.

## 3. Strings

```
$ strings Compiled
...
Password:
DoYouEven%sCTF
Correct!
Try again!
StringsI
sForNoob
```

Three things stand out:

- `DoYouEven%sCTF` contains a `%s`, so it is a format string rather than a message.
- `StringsI` and `sForNoob` look like fragments of a longer string.
- The imports include `scanf`, `strcmp`, `printf` and `fwrite`, which suggests: read input, compare, print a result.

## 4. Static analysis

I disassembled `main` with `objdump -d -M intel Compiled`.

### The decoy

The first instructions load constants onto the stack:

```
movabs rax, 0x4973676e69727453
movabs rdx, 0x626f6f4e726f4673
mov    WORD PTR [rbp-0x30], 0x73
```

These bytes are little-endian ASCII. Decoded, they spell `StringsIsForNoobs`. The buffer is never read again, so it is a decoy and not the password.

### The `scanf` call

```
lea rdi, [rip+...]   ; 0x200f
call scanf
```

The format string for `scanf` is the string at `0x200f`, which is `DoYouEven%sCTF`. So:

- the input must begin with the literal text `DoYouEven`
- whatever follows is read into the buffer with `%s`

### The comparison

Two `strcmp` calls follow, against strings in `.rodata`:

| Address  | String         |
|----------|----------------|
| `0x201e` | `__dso_handle` |
| `0x202b` | `_init`        |

I dumped `.rodata` to resolve those addresses:

```
$ objdump -s -j .rodata Compiled
```

The branch logic works out like this:

1. If the buffer equals `__dso_handle`, the result is `Try again!`.
2. Otherwise the buffer is compared against `_init`.
3. If it equals `_init`, the result is `Correct!`.

So the buffer must equal `_init`. Because `scanf` consumes the `DoYouEven` prefix first, the full input is `DoYouEven_init`.

## 5. Solution

```
$ echo 'DoYouEven_init' | ./Compiled
Password: Correct!
```

Entering `_init` alone fails, because `scanf` expects the `DoYouEven` prefix and reads nothing into the buffer without it.

**Password:** `DoYouEven_init`

## Takeaways

- Look at how `scanf` is called. Its format string constrains what input is accepted.
- Not every string in `strings` output is what it looks like. Follow the references in the disassembly.
- Decoys such as the stack-built string are common. Trace the data flow to the comparison that decides the branch.
- Strings built from `mov` immediates can be decoded by hand: convert the hex to bytes and reverse for little-endian.
