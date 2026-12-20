# CTF prep for the college CTF, Tue 29 Dec 2026

One sheet. Practise from 21 to 28 Dec (1 to 1.5 h a day), then use this as your cheat sheet on the day. Only attack the CTF's own targets and practice labs.

## Prep days

| Day | Focus | Practice |
|---|---|---|
| Mon 21 Dec | Setup | Kali VM, Burp Suite, CyberChef open; picoCTF account; 2 General Skills challenges |
| Tue 22 Dec | Encoding and crypto | 3 picoCTF Cryptography challenges |
| Wed 23 Dec | Web 1 | 3 picoCTF Web Exploitation challenges |
| Thu 24 Dec | Web 2 | PortSwigger: the two SQL injection Apprentice labs (hidden data in WHERE clause; login bypass) |
| Fri 25 Dec | Forensics | 3 picoCTF Forensics challenges |
| Sat 26 Dec | Network + Linux (2 h) | 1 picoCTF pcap challenge; OverTheWire Bandit levels 0 to 10 |
| Sun 27 Dec | Timed round (2 h) | 6 challenges, any category, 20 min cap each; add every command that worked to this sheet |
| Mon 28 Dec | Light | Re-read this sheet, check tools run, sleep early |

## On the day

1. Read every challenge first. Start with the most-solved ones.
2. Timebox 30 minutes per challenge, then move on and come back.
3. Note the flag format (for example `flag{...}`) and grep for it everywhere.
4. Keep a log: challenge, what you tried, what worked. It becomes your write-up on 30 Dec.

## First moves on any file

```
file thing
strings -n 6 thing | grep -i flag
xxd thing | head
exiftool thing
binwalk thing
```

## Encoding and crypto

| You see | It is probably | Try |
|---|---|---|
| A-Z a-z 0-9 + / and ends in = | Base64 | `echo 'STR' \| base64 -d` |
| Only 0-9 a-f | Hex | `echo 'STR' \| xxd -r -p` |
| A-Z and 2-7, ends in = | Base32 | `echo 'STR' \| base32 -d` |
| Letters look shifted | Caesar / ROT13 | `echo 'STR' \| tr 'A-Za-z' 'N-ZA-Mn-za-m'`, or CyberChef ROT13 with every amount |
| Unknown layers | Several encodings | CyberChef "Magic" operation |
| Substitution text | Letter mapping | quipqiup.com |
| RSA with tiny e, or n you can factor | Weak RSA | factordb.com for n; integer cube root of c when e = 3 |

Single-byte XOR brute force:

```
python3 -c "d=bytes.fromhex('HEX');[print(k,bytes(b^k for b in d)) for k in range(256)]" | grep -i flag
```

## Web

- View source (Ctrl+U), then check `/robots.txt`, `/.git/`, `/backup`, comments and JavaScript files.
- Cookies and local storage in DevTools: change `admin=false` to `true`, decode base64 values.
- Burp: Proxy to intercept, Repeater to change and resend a request, Decoder for encodings.
- SQL injection login bypass: username `admin'-- -` or `' OR 1=1-- -`.
- Command injection in an input that runs a command: `; ls`, `| cat flag.txt`, `$(id)`.
- Path traversal: `../../../../etc/passwd` in a file or page parameter.
- JWT: decode at jwt.io, look at the `alg` and the claims.

## Forensics and stego

```
exiftool img.jpg               # hidden comments, GPS, author
binwalk -e file                # extract embedded files
foremost -i file               # carve files
steghide extract -sf img.jpg   # try an empty password first
zsteg img.png                  # PNG/BMP least-significant-bit data
pngcheck -v img.png            # broken PNG headers
```

Wireshark: filters `http`, `dns`, `tcp.stream eq 3`; right-click, Follow, TCP Stream; File, Export Objects, HTTP.

## Passwords and hashes

```
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
zip2john secret.zip > h.txt && john h.txt
hashcat -m 0 hash.txt /usr/share/wordlists/rockyou.txt   # -m 0 = MD5, 100 = SHA1, 1400 = SHA256
```

Identify a hash by its length: 32 hex = MD5, 40 = SHA1, 64 = SHA256.

## Linux and network

```
nc host port                                  # talk to a service
nmap -sC -sV host                             # services and versions
find / -perm -4000 -type f 2>/dev/null        # SUID binaries
grep -rI "flag{" . 2>/dev/null                # search a folder
```

## Reversing basics

```
strings bin | grep -i flag
ltrace ./bin        # see strcmp against the password
chmod +x bin && ./bin
```

Open in Ghidra, find `main`, and read the comparison.

## Practice list

- picoCTF practice: General Skills, Cryptography, Web Exploitation, Forensics (sort by most solved).
- PortSwigger Web Security Academy: SQL injection Apprentice labs.
- OverTheWire Bandit: levels 0 to 10.
