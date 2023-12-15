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
