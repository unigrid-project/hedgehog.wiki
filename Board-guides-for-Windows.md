# Board guides for Windows

Step-by-step guides for board members who work on Windows. No experience with a terminal is needed: every step
gives the text to type and a picture of the answer.

| Guide | What it does |
| --- | --- |
| [Minting tokens](Guide-minting-tokens) | Gives new coins to an address |
| [Setting the maximum supply](Guide-maximum-supply) | Sets how many coins mints may add up to |
| [Approving legacy addresses](Guide-legacy-whitelist) | Lists the old addresses that may migrate |
| [Replacing a board key](Guide-replacing-a-board-key) | Switches a lost or leaked key off and a new one on |

## How it works

The network keeps its shared settings in small signed records called *sporks*. The list of mints is one, the
maximum supply is another. Every node holds a copy.

A spork changes only when **two board members sign the change with two different keys**:

1. The first member *proposes* the change. Nothing happens yet.
2. The second member checks the proposal and *co-signs* it. The change now counts, and the nodes pass it on to
   each other.

The second member has **60 minutes**. After that the proposal is dropped and the first member proposes again, so
agree on a time and stay in touch, for example on a call.

In the guides, Anna proposes and Ben co-signs. Each works on their own computer, with their own node and their own
key.

> The pictures come from a practice network with keys made for it. Your addresses, keys, dates and digests differ.
> Yours also show your own user name, and the title of your window reads differently.

## Get ready, once

### 1. Install Hedgehog

Follow [Running on Windows](Running-on-Windows) up to and including the step that prints the help. Download version
**0.0.9** or later, `hedgehog-0.0.9-win64.exe`, and no older one.

To check the download, open the file `SHA256SUMS` of the same release and compare the code in the line of your file
with the one that this prints:

```
certutil -hashfile $HOME\Downloads\hedgehog-0.0.9-win64.exe SHA256
```

### 2. Make a folder for it

Open PowerShell: press the Windows key, type `powershell` and press Enter. Type each line below and press Enter
after it. To paste a line that you copied, click the right mouse button in the window.

```
mkdir $HOME\Hedgehog
Move-Item -Force $HOME\Downloads\hedgehog-0.0.9-win64.exe $HOME\Hedgehog\hedgehog.exe
cd $HOME\Hedgehog
```

The first line makes the folder, the second moves the program there under a shorter name, and the third goes to the
folder. A later version has its own number in the second line. **Every time you open PowerShell, start with `cd $HOME\Hedgehog`.**

### 3. Start the node

```
.\hedgehog daemon
```

![A PowerShell window in which the node runs](images/board-node.png)

**The lines that start with `WARNING` are normal.** Almost every command prints them first; skip over them, here and
in all of the guides.

Allow the node through Windows Defender Firewall when Windows asks. This window belongs to the node now. **Open a second
PowerShell window** for the commands of the guides.

The node runs on when you close its window. To stop it, type this in the second window:

```
.\hedgehog cli stop
```

The first start downloads several hundred megabytes. Give a new node some minutes to find the others.

### 4. Put your board key in the folder

Your private board key signs in your name. It belongs in the file `board.key` in this folder.

- Never send the private key to anyone, the other board members included, and never paste it into a chat.
- Never leave the folder open to others, and keep a copy of the file offline, such as on a USB stick in a safe.

**You have a key already.** Open the file in Notepad, and answer Yes when Notepad asks whether to create it:

```
notepad board.key
```

Paste the key, save with Ctrl+S and close Notepad. The file holds the private key alone, or the two lines
`Private Key: …` and `Public Key: …`. Then type `dir`: the list must show `board.key`. If it shows `board.key.txt`, run
`Rename-Item board.key.txt board.key`.

**You are a new member and have no key.** Make one. **Never run this when `dir` shows a `board.key`: it overwrites the
key, and nothing brings it back.**

```
.\hedgehog util key-generate | Out-File -Encoding ascii board.key
Select-String "Public Key" board.key
(Select-String "Public Key: (\w+)" board.key).Matches[0].Groups[1].Value | Set-Clipboard
```

![The public key of the new key file](images/board-key-make.png)

The second line shows the **public** key, which is the part that you give to the board, and the third copies it. Press
Ctrl+V to put it in your message; `Get-Clipboard` shows what was copied. Do not open `board.key` to copy from it, as
the private key is in there too. The key signs nothing until the board has [added it](Guide-replacing-a-board-key).

### 5. Check that it works

```
.\hedgehog cli gridspork-get mint-supply
```

![The maximum supply as the node holds it](images/board-check.png)

`"counting" : true` means that two current board keys signed the setting. `No Content` means that your node has
not received it yet: wait some minutes and try again.

## Good to know

**Files need their full path.** Hedgehog 0.0.9 does not look for a file in the folder that PowerShell is in. Always
write `$HOME\Hedgehog\` in front of the name, as the guides do. `$HOME` stands for your own user folder.

**Changing an example before you run it.** Text in `<…>` stands for a value of your own: put the value in its place
and leave out the `<` and the `>`. Paste the command into Notepad, change it there, check it, and only then copy it
into PowerShell. In PowerShell the mouse does not move the cursor; the arrow keys do. When you paste several lines,
press Enter after the last one, and paste anyway if Windows warns about it.

**Copying a digest.** Each proposal has a *digest*, a code of 128 characters that names it. Do not type it, and do
not mark it with the mouse, as it runs over two lines. These three lines show what waits and copy the digest for you:

```
$waiting = $null; $waiting = .\hedgehog cli gridspork-pending | Out-String | ConvertFrom-Json
$waiting | ForEach-Object { "$($_.type) $($_.digest)" }
$waiting.digest -join " " | Set-Clipboard
```

![The digest of the waiting proposal](images/board-digest.png)

`Get-Clipboard` shows what was copied. Press Ctrl+V to put it in your message. In PowerShell, click the right mouse
button to paste. A red error about JSON means that no proposal waits.

When the second line shows more than one proposal, all of their digests are copied. Send only your own, here that of
a mint; the other types are `MINT_SUPPLY` and `LEGACY_WHITELIST`:

```
($waiting | Where-Object type -eq "MINT_STORAGE").digest | Set-Clipboard
```

**When a command fails.** A proposal went through only when the answer says `Accepted`, and a co-signature only when
it says `Co-signed`. Otherwise the reason is in one of two places:

- A long help text follows: scroll up to your command. The reason is right below it, after any `WARNING` lines.
- No help text follows: the reason is the last line, just above the new prompt.

Here the name of the key file was mistyped:

![An error in the first line, with the help text below it](images/board-error.png)

| Message | What to do |
| --- | --- |
| `Could not reach the node at …` or `No REST token in …; is the daemon running? …` | Start the node, see step 3 |
| `There is no board key file …` | Check the name of the file with `dir`, and that `$HOME\Hedgehog\` stands in front of it |
| `… holds more than a board key` or `… cannot be read as a board key …` | The file holds something other than the key, or was saved in another text format. For the second, run `Get-Content board.key \| Out-File -Encoding ascii board2.key` and use `$HOME\Hedgehog\board2.key` |
| `The board key is not one of the current board keys of the network …` | The key is not active; use the current one |
| `The node holds no … spork, so nothing was signed; give --first-version …` | Your node may not be up to date: wait some minutes and try again. Add `--first-version` only when the whole board agrees that the network has never had this setting, as it replaces what the network holds. The member who co-signs then adds it with the type, such as `--first-version LEGACY_WHITELIST` |
| `No spork awaits a co-signature under …` | The proposal has not reached your node yet: wait some minutes and try again. Otherwise it is older than 60 minutes, was replaced by a newer one, or is co-signed already |
| `… refused: A second, different network key has to co-sign the spork` | The member who proposed cannot co-sign |

More messages are explained in [Changing a spork](Changing-a-spork#when-co-signing-fails).
