# TryHackMe "Corridor" Writeup (IDOR)

## What the challenge says

"You have found yourself in a strange corridor. Can you find your way back to where you came?"

It also tells you to look at the hex values in the URL and says they look like hashes. That's basically a big hint that this is an IDOR challenge.

## What I was learning

IDOR stands for Insecure Direct Object Reference. Basically it means a website lets you access stuff just by changing an ID in the URL, without actually checking if you're supposed to see it. I hadn't really done one of these before this room.

## Step 1: Looking around

I opened the machine's IP in Firefox and found a corridor with a bunch of doors. When I clicked on a door, the URL changed and had a long hex string tacked onto the end, like this:

```
http://<TARGET\\\_IP>/door/<some\\\_hex\\\_string>
```

I clicked through every door I could find and there were 13 of them total. Each one had its own different hex string.

## Step 2: Figuring out the hash

All the hex strings were 32 characters long. That's the normal length for MD5, so I guessed that's what it was.

To check, I hashed a few small numbers on my own machine:

```bash
echo -n "1" | md5sum
```

The result matched the hash from the first door. So that confirmed it, the doors were just MD5 hashes of the numbers 1 through 13.

## Step 3: Finding the missing door

The description says to find my way "back to where you came from." Since the doors went from 1 to 13, that made me think there might be a door 0 that isn't linked anywhere on the site but might still work if I typed it in myself.

I hashed 0 the same way:

```bash
echo -n "0" | md5sum
```

Then I took that hash and put it into the URL where a door hash normally goes:

```
http://<TARGET\\\_IP>/door/<md5\\\_hash\\\_of\\\_0>
```

That page wasn't linked anywhere in the normal site, but since the server just checks if the hash is valid and doesn't actually check if you're allowed to be there, it loaded anyway and gave me the flag.

## Flag

```
flag{2477ef02448ad9156661ac40a6b8862e} 
```

## Why this happens

The site used predictable IDs (just MD5 hashes of small numbers) instead of something random and hard to guess. It also didn't check permissions on the server side, it just trusted that if you had a "valid looking" hash you were allowed to see that page. Since the numbers were small and easy to guess, I could just generate my own hash for a number that wasn't supposed to be reachable.

## How this could be fixed

* Use random IDs (like a UUID) instead of hashing small predictable numbers
* Actually check server side if the logged in user/session is allowed to view that specific resource, instead of just trusting the URL

## Tools I used

* Firefox, just to click around manually
* `md5sum` in the terminal to generate and check hashes

## What I learned

Just because an ID in a URL looks random doesn't mean it's actually secure. If the thing being hashed is easy to guess, you can just make your own hash and try it. Obscurity is not the same as actual access control.

