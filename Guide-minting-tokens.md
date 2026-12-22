# Minting tokens

*Minting* gives new coins to an address. The board does it by adding a line to the *mint spork*, the list of
mints that every node holds. Do the steps of [Board guides for Windows](Board-guides-for-Windows#get-ready-once)
first.

## How it works

Each line of the list holds an address, a moment and an amount:

| Address | Starts with | The moment is |
| --- | --- | --- |
| Address of an Ethereum-style wallet | `0x` | a date and time, given with `--time` |
| Old Unigrid address | `H` | a block height of the old chain, given with `--height` |

- Once two board members have signed, every node adds the amount to the balance of the address. For a `0x`
  address the node shows it at once, even when the date lies ahead.
- **The address and the moment together name the line.** Give the same two again and the new amount *replaces*
  the old one. Give another moment and the address gets a *further* mint.
- A line cannot be deleted. To [take a mint back](#take-a-mint-back), its amount is set to 0.
- The mints still to be made can never add up to more than the [maximum supply](Guide-maximum-supply).

## Before you start

Agree on these in writing, all board members who sign:

- [ ] The address, copied from the wallet of the receiver and never typed by hand
- [ ] The amount in coins, with a point for decimals: `500` or `12.5`
- [ ] The date and time
- [ ] Who proposes, who co-signs, and when both are at their computers

## 1. Anna proposes the mint

This mints 500 coins to a `0x` address, dated 1 March 2027 at 12:00 UTC:

```
.\hedgehog cli gridspork-grow mint-storage --address 0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAed --time 2027-03-01T12:00:00Z -D 500 --key-file $HOME\Hedgehog\board.key
```

Replace the address after `--address`, the moment after `--time` and the amount after `-D`. Write the moment as
year-month-day, `T`, hours:minutes:seconds and `Z`, in UTC. Check the line before you press Enter: **the command
does not ask again.**

![The proposed mint, with Accepted and the digest marked](images/mint-propose.png)

`Accepted` means that your node holds the proposal. [Copy the **digest**](Board-guides-for-Windows#good-to-know) and
send it to Ben.

If you made a mistake, tell Ben not to co-sign. The proposal is dropped after 60 minutes, and until then a new
proposal would carry the mistake along.

## 2. Ben checks the proposal

Ben checks on their own computer, against what was agreed and not against what Anna's message says.

```
.\hedgehog cli gridspork-pending
```

![The waiting proposal, with its type, digest and the new mint marked](images/mint-pending.png)

It can take some minutes until the proposal reaches Ben's node. Until then the answer is
`No sporks await a co-signature`.

The proposal holds the *whole* list, hundreds of lines on the real network. To see only what changes, copy these
five lines, paste them into PowerShell and press Enter:

```
$held = $null; $held = .\hedgehog cli gridspork-get mint-storage | Out-String | ConvertFrom-Json
$new = $null; $new = .\hedgehog cli gridspork-pending | Out-String | ConvertFrom-Json | ForEach-Object { $_ } | Where-Object type -eq "MINT_STORAGE"
function Rows($spork) { $spork.data.mints.PSObject.Properties | ForEach-Object { "$($_.Name) = $($_.Value)" } }
Compare-Object (Rows $held) (Rows $new) | ForEach-Object { "$($_.SideIndicator) $($_.InputObject)" }
"digest $($new.digest)"
```

Lines with `=>` are in the proposal, lines with `<=` are on the list today. A new mint is one `=>` line. A changed
amount is one of each. With no such line, do not co-sign: nothing changes, or no mint waits on this node.

The number after the `/` is the date, counted in seconds since 1970. This line turns it into a date in UTC. **Replace
`1803902400` with the number of your own proposal:**

```
[DateTimeOffset]::FromUnixTimeSeconds(1803902400).ToString("u")
```

![The one line that the proposal adds, and its date](images/mint-compare.png)

Go on only when **all** of this holds:

- [ ] There is exactly the change that was agreed, and no other line
- [ ] The address is right; Hedgehog shows a `0x` address in small letters
- [ ] The amount is right
- [ ] The date is right
- [ ] The digest is the one that Anna sent

## 3. Ben co-signs

**This makes the mint count. The command signs at once and does not ask again.** Replace `<digest>` with the
digest:

```
.\hedgehog cli gridspork-cosign --key-file $HOME\Hedgehog\board.key <digest>
```

![The co-signed mint](images/mint-cosign.png)

`Co-signed` followed by the digest means that it is done. The key that proposed cannot do this step:

![A co-signature with the key that proposed is refused](images/mint-same-key.png)

## 4. Both check the result

```
$held = .\hedgehog cli gridspork-get mint-storage | Out-String | ConvertFrom-Json
$held.counting
$held.data.mints | Format-List
```

![The list of mints, which counts](images/mint-check.png)

`True` says that the list counts. This shows the balance of the address, with the mint in it. Replace the address at
the end with the one that you minted to:

```
$token = Get-Content $env:APPDATA\Unigrid\Hedgehog\rest.token
curl.exe -k -H "Authorization: Bearer $token" https://localhost:52884/bootstrap/address/0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAed
```

![The balance of the address](images/mint-balance.png)

When Anna's node shows it as well, the mint has reached the network.

## Mint to an old Unigrid address

An old address takes a block height in place of a date. The height must lie **above the last block of the
snapshot**, as a mint at or below it adds nothing. This shows that block as `Tip height`:

```
.\hedgehog bootstrap info
```

![The tip height of the snapshot](images/mint-tip.png)

Agree on a height above it, and propose with `--height`:

```
.\hedgehog cli gridspork-grow mint-storage --address H85NKRD9KEEWJS7wP5QuN2Nb5svXfnKwGK --height 3400000 -D 250 --key-file $HOME\Hedgehog\board.key
```

![The proposed mint to an old address](images/mint-legacy.png)

Checking and co-signing are the same as above. The number after the `/` is the height.

## Take a mint back

Propose the same address and the same moment with the amount 0, then check and co-sign it like any mint:

```
.\hedgehog cli gridspork-grow mint-storage --address 0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAed --time 2027-03-01T12:00:00Z -D 0 --key-file $HOME\Hedgehog\board.key
```

![The mint set to 0](images/mint-cancel.png)

## When it does not work

| Message | What to do |
| --- | --- |
| `The address … does not hold the checksum of its mixed case, so it was mistyped` | Copy the address from the wallet again |
| `The address … carries no checksum, so a mistyped character would go unnoticed …` | Copy the address as the wallet shows it, in large and small letters |
| `The time … has already passed …` | For a new mint, give a later date. To correct the amount of a line that is on the list already, keep its date and add `--allow-past`: a later date would add a second mint |
| `The mints still to be made would add up to …, above the maximum supply of …` | Mint less, or [raise the maximum supply](Guide-maximum-supply) first |

![A mistyped address is refused](images/mint-mistyped.png)

The table in [Board guides for Windows](Board-guides-for-Windows#good-to-know) has the messages that every guide
shares.
