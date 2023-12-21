Welcome to the cypher wiki!

This tool is was created thanks to my interest in cybersecurity and cryptography and also thanks to my software engineering background.
It is based on the [cryptopals challenges](https://www.cryptopals.com/). As the challenges aren't scored, there's no harm in people showing off their solutions as with other challenge sites. The purpose of the challenges are to learn about real world cryptography and their vulnerabilities.

About a year ago, I started working on these challenges in rust, but my goal was to complete the challenges, not to make any application. This time, the goal is to both complete the challenges, and create a tool capable of performing the tasks the challenges ask for, such as identifying a particular vulnerable ciphertext in a large list of ciphertexts.

I just completed Challenge 10, which so far is not particularly useful, but the tool is coming along nicely and I can show you what it looks like. Below I'll go through the challenges I've solved to show off how cypher works. The `cypher` command has many subcommands, and each of those subcommands may have sub commands (think like how docker has `docker pull`, `docker push`, or how git has `git add`, `git commit`, etc.
`cypher` follows the same paradigm of using subcommands to group related features.

Every command is self documenting, there is no `-h` option. Just run the command without any arguments to see the help message.
```shell
$ cypher
Welcome to cypher, the encryption cracking toolkit
...
COMMANDS:
  help        prints this help message
  analyze     analyze ciphertext
  base64      base64 encoding utilities
  crack       encryption cracking utilities
  decrypt     Decryption utilities
  print       Print the input to stdout
  xor         xor on cli arguments

$ cypher xor
Usage:
  xor a b
  xor hex:deadbeef four
  xor base64:aGVsbG8= hello
...

$ cypher crack
The crack utility implements some encryption cracking techniques

Commands:
  sbx     Crack single byte xor cipher
  rbx     Crack repeating xor cipher
```

## Challenge 1 - Convert hex to base64
```
$ cypher base64 -e Hello # By default, data is treated as a string
SGVsbG8=

$ cypher base64 -e hex:48656c6c6f # When prefixed with 'hex:' it is parsed into bytes first
SGVsbG8=

$ cypher base64 -e base64:SGVsbG8= # When prefixed with 'base64': it is also preprocessed
SGVsbG8=
```

Bonus, this is not part of the challenge, but you can also decode hex/base64
```
$ cypher print hex:48656c6c6f
Hello

$ cypher print base64:SGVsbG8=
Hello
```

## Challenge 2 - Fixed length xor

XOR two strings of the same length
```
$ cypher xor hex:1c0111001f010100061a024b53535009181c hex:686974207468652062756c6c277320657965
746865206b696420646f6e277420706c6179
```

## Challenge 3 - Single byte xor cipher

The single byte xor cipher is where all bytes of some plaintext are xor'd with the same byte to create a ciphertext.
It's about as secure as a caesar cipher.
There is some rudimentary frequency analysis implemented to attempt to determine if some buffer is storing english plaintext.
I created an "Analyzer" interface, so in theory other languages could be plugged in, but right now only english is supported.

For this kind of task I created the `crack` subcommand

```
$ cypher crack sbx hex:1b37373331363f78151b7f2b783431333d78397828372d363c78373e783a393b3736
Potential Keys:
  0x58 | Score 0.60 | Message: Cooking MC's like a pound of bacon
  0x5F | Score 0.55 | Message: Dhhlni`'JD t'knlb'f'whric'ha'efdhi
  0x72 | Score 0.55 | Message: iEEACDM
Yi
FCAO
K
ZE_DN
EL
HKIED
  0x55 | Score 0.50 | Message: Nbbfdcj-@N*~-adfh-l-}bxci-bk-olnbc
  0x5A | Score 0.50 | Message: Ammikle"OA%q"nkig"c"rmwlf"md"`caml
```

Cypher tries all 255 xor keys, and gives a score to each "plaintext", the highest scores appear on top.
There is also an optional `-v` argument to this command which will dump all 255 possibilities to unique files for manual inspection.

## Challenge 4 - Detect single byte xor

Given a list of ciphertexts, find the one "encrypted" with single byte xor.

I didn't like the idea of making cypher process a bunch of different ciphertexts in the program.
It's meant to perform specific tasks. Though maybe a `find` subcommand could be good in the future.
For now, this is what the `analyze` command is for. It takes a given cyphertext, performs some tests, and returns a score.

```
$ for i in $(cat 4.txt); do
> echo $i
> cypher analyze hex:$i
> echo ---------------------
> done > analysis

$ head analysis
0e3647e8592d35514a081243582536ed3de6734059001e3f535ce6271032
English         | 0.0500
Single Byte Xor | 0.3500
ECB128          | 0.0000
ECB256          | 0.0000
---------------------

$ # Manually review the results / script something to find the highest score for Single Byte Xor
7b5a4215415d544115415d5015455447414c155c46155f4058455c5b523f
English         | 0.2500
Single Byte Xor | 0.6500
ECB128          | 0.0000
ECB256          | 0.0000
---------------------

$ cypher crack sbx hex:7b5a4215415d544115415d5015455447414c155c46155f4058455c5b523f
Potential Keys:
  0x35 | Score 0.65 | Message: Now that the party is jumping

  0x29 | Score 0.55 | Message: Rsk<ht}h<hty<l}nhe<uo<viqlur{
  0x08 | Score 0.50 | Message: sRJIU\IIUXM\OIDTNWHPMTSZ7
  0x0E | Score 0.50 | Message: uTLSZOS^ZIOBHNVKRU\1
  0x15 | Score 0.50 | Message: nOW
```

## Challenge 5 - Repeating key xor

Subcommand `rbx` under `xor` works for this. `rbx` stands for repeating byte xor, which i suppose sounds like the same as single byte xor.
I could change it, but I've already ingrained `rbx` as meaning this repeating key operation in my mind, so I'll allow it to stay.

```
$ cypher xor rbx ICE "Burning 'em, if you ain't quick and nimble"
0b3637272a2b2e63622c2e69692a23693a2a3c6324202d623d63343c2a26226324272765272a282b2f20
```

## Challenge 6 - Break repeating key xor

This one was hard thanks to having to turn rows into columns and do a lot of weird indexing so that every byte xor'd with a specific byte of the key is all lined up.
It's a hard programming task in general, and even harder in C.
According to valgrind, I've done this successfully without any memory leaks or out of bounds reads!
(Well except for a leak I have with the base64 decoding which I'm not sure is my own fault or openssl's)

Along with the `hex:` and `base64:` prefixes, there's also `file:` to use the file's contents as the input and `file.b64:` to read the file, base64 decode it, and use that as the input.
For this challenge, a base64 encoded file is provided.

```
$ cypher crack rbx file.b64:6.txt
Found 5 potential keys
0:   29 Bytes -> hex:5465726d696e61746f7220583a204272696e6720746865206e6f697365
1:   38 Bytes -> hex:722669694e6f2074754f692a724f214e686920726e206e686948442020206369216868686874
2:   13 Bytes -> hex:746f206953696972696e217448
3:    9 Bytes -> hex:204f20694f206e6e6f
4:   16 Bytes -> hex:726968216f696f49206e6e69204e6e26

$ cypher print hex:5465726d696e61746f7220583a204272696e6720746865206e6f697365
Terminator X: Bring the noise 
```

## Challenge 7 - AES in ECB mode

This is implemented using openssl's EVP (envelope) interface.

```
$ cypher decrypt aes-128-ecb "YELLOW SUBMARINE" file.b64:7.txt
I'm back and I'm ringin' the bell 
A rockin' on the mike while the fly girls yell 
In ecstasy in the back of me 
Well that's my DJ Deshay cuttin' all them Z's 
Hittin' hard and the girlies goin' crazy 
Vanilla's on the mike, man I'm not lazy. 
...
```

## Challenge 8 - Detect AES in ECB

This is another analyzer task. Same steps as detecting single byte xor, but look at the ECB128 row.
I'm actually not sure if I got this one right. The message doesn't decrypt with "YELLOW SUBMARINE" but maybe that's on purpose so you can't just attempt to decrypt the message to solve this one.

The ciphertext below has a score of 0.3 for the ECB128 analyzer, all others have a score of 0 so I assume its correct.

```
$ for cipher in $(cat 8.txt); do
> echo $cipher
> cypher analyze base64:$cipher
> echo --------------------
> done > analysis

# Manually review analysis file.
d880619740a8a19b7840a8a31c810a3d08649af70dc06f4fd5d2d69c744cd283e2dd052f6b641dbf9d11b0348542bb5708649af70dc06f4fd5d2d69c744cd2839475c9dfdbc1d46597949d9c7e82bf5a08649af70dc06
f4fd5d2d69c744cd28397a93eab8d6aecd566489154789a6b0308649af70dc06f4fd5d2d69c744cd283d403180c98c8f6db1f2a3f9c4040deb0ab51b29933f2c123c58386b06fba186a
English         | 0.2500
Single Byte Xor | 0.3500
ECB128          | 0.3000
ECB256          | 0.0000
--------------------
```

## Challenges 9 and 10 - Implement PKCS padding and CBC mode

PKCS padding is implemented internally, but there's no functions to expose it as I don't find it particularly useful as a cli tool.
However you can see below that the result is unpadded.

```bash
# Create test file
$ echo "Hello" > test
# Encrypt with openssl, cypher doesn't have encryption capabilities via CLI at the time of writing
$ openssl enc -e -aes-128-cbc -K 59454c4c4f57205355424d4152494e45 -iv 59454c4c4f57205355424d4152494e45 -in test -out test.enc
# Show that the data is encrypted
$ cat test.enc
���'Y�bc�
         ��9�$ 
# Decrypt with cipher
$ cypher decrypt aes-128-cbc "YELLOW SUBMARINE" "YELLOW SUBMARINE" file:test.enc
Hello
```

## Challenge 11 - An ECB/CBC detection oracle

`encryption_oracle` is a program that encrypts user input under a random key.
It randomly decides to encrypt via ECB mode or CBC mode.
`cypher` can analyze this program's output to determine which mode of encryption is being used.

```bash
$ ./encryption_oracle aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | cypher analyze base64:-
English         | 0.0000
Single Byte Xor | 0.3000
ECB128          | 0.0000 <-- CBC mode detected
ECB256          | 0.0000
$ ./encryption_oracle aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa | cypher analyze base64:-
English         | 0.0000
Single Byte Xor | 0.4000
ECB128          | 0.0500 <--- ECB mode detected
ECB256          | 0.0000
```

An explanation may be in order here.
The score for ECB detection is done by analyzing the number of duplicate ciphertext blocks.
By encrypting the string of a's (exactly 32), then ECB mode encryption will produce 2 identical blocks, which will result in a score of 0.05.
(5 points for each duplicate block found)

## Challenge 12/14 - Byte-at-a-time ECB decryption

ecbleak targets the case where user input is ECB encrypted with some unknown data appended on to it.
If we have access to the program/mechanism that encrypts plaintext, then we can repeatedly send some malicious
plaintext blocks to determine unknown text.

The `ecbleak` cracker implements this algorithm which creates a block that is one byte short. This will include one byte
of the unknown plaintext in the block, then it replaces the missing byte with a value of 0-255 until it gets a matching
ciphertext block. Then we know what the unknown byte was. The next one will be 2 bytes short, and it repeats this process.

The `ecbleak` cracker is BYOP (bring your own program). `ecb_leak` is a demo program that encrypts command line arguments.
`cypher` will replace the text "FUZZ" with the data it wants to send to the encryption program.
In theory, this could be a shell script that passes along the requests to an http server, or another program.
This makes the algorithm usable for almost any ECB encryption program

Some limitations, this implementation runs via shell commands, so it can't decrypt certain bytes (i.e. ", or 0x00, and other special characters interpreted by the shell). A workaround could be to include some encoding and let the target program/shell script convert the encoded bytes into whatever format they need to be.

Also, the implementation solves challenges 12 and 14, as it scans the ciphertext to search for the block that we control, and works from there.

```bash
$ cypher crack ecbleak "./ecb_leak \"12345678901234561234FUZZ\"" 2>/dev/null
Our input cross two blocks when we insert 13 bytes
Determined block size to be 16 at offset 16
Message: Rollin' in my 5.0
With my rag-top down so my hair can blow
The girlies on standby waving just to say hi
Did you stop? No, I just drove by
```
