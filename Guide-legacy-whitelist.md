# Approving legacy addresses

The *legacy whitelist* names the addresses of the old Unigrid chain that the board approved for migration. Do the
steps of [Board guides for Windows](Board-guides-for-Windows#get-ready-once) first.

## How it works

- The list is a text file with one address per line.
- **A new list replaces the whole old one.** An address that you leave out is no longer approved. Always start
  from the file of the last time, and add to it.
- Hedgehog checks that every address holds coins in the snapshot of the old chain, or is owed a mint, and refuses
  the list otherwise.
- The network stores each address as a code of 40 characters, its *hash*. The commands show the hashes, not the
  addresses.

## 1. Anna writes the list

Open the file of the last time in Notepad. If you do not have it, get it from the member who proposed last. Start a
new file only when the board has never approved a list.

```
notepad approved.txt
```

Put each address on a line of its own. What follows a `#` is a note for you and is ignored. Save the file with
the encoding **UTF-8**, not "UTF-8 with BOM".

![The list in Notepad](images/whitelist-notepad.png)

## 2. Anna proposes the list

```
.\hedgehog cli gridspork-set legacy-whitelist -D $HOME\Hedgehog\approved.txt --key-file $HOME\Hedgehog\board.key
```

![The proposed list](images/whitelist-propose.png)

Send Ben the [**digest**](Board-guides-for-Windows#good-to-know) and the file `approved.txt`.

## 3. Ben checks the list

Ben first reads `approved.txt` and compares its addresses with what the board agreed. Ben saves the file in the
`Hedgehog` folder on their own computer, and then checks that the proposal holds the same addresses. It can take some
minutes until the proposal reaches Ben's node. Copy all of these lines, paste them into PowerShell and press Enter:

```
$digits = "123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz"
function Hash($address) {
    $number = [bigint] 0
    foreach ($c in $address.ToCharArray()) { $number = $number * 58 + $digits.IndexOf($c) }
    $hex = $number.ToString("x50")
    $hex.Substring($hex.Length - 48, 40)
}
$listed = Get-Content approved.txt | ForEach-Object { ($_ -split "#")[0].Trim() } | Where-Object { $_ }
$new = $null; $new = .\hedgehog cli gridspork-pending | Out-String | ConvertFrom-Json | ForEach-Object { $_ } | Where-Object type -eq "LEGACY_WHITELIST"
$held = $null; $held = .\hedgehog cli gridspork-get legacy-whitelist | Out-String | ConvertFrom-Json
$proposed = @($new.data.approvedLegacyAddresses | Where-Object { $_ })
$wrong = Compare-Object @($listed | ForEach-Object { Hash $_ } | Sort-Object -Unique) $proposed
$held.data.approvedLegacyAddresses | Where-Object { $new -and $_ -and $proposed -notcontains $_ } | ForEach-Object { "REMOVED $_" }
if (!$new) { "NO LIST WAITS" } elseif ($wrong) { "DIFFERENT, do not co-sign" } else { "Same list, $($proposed.Count) addresses, digest $($new.digest)" }
```

![The proposal holds the same list as the file](images/whitelist-compare.png)

- [ ] Every address in the file was agreed
- [ ] The last line reads `Same list`, with the right number of addresses
- [ ] The digest in that line is the one that Anna sent
- [ ] No line starts with `REMOVED`, unless the board agreed to take that many addresses out

`NO LIST WAITS` means that the proposal has not reached the node yet: wait some minutes and try again. After
`DIFFERENT`, or when an address is wrong, do not co-sign. Anna corrects the file and proposes it again; the new
proposal replaces the first and has a new digest.

## 4. Ben co-signs

**The command signs at once and does not ask again.** Replace `<digest>` with the digest:

```
.\hedgehog cli gridspork-cosign --key-file $HOME\Hedgehog\board.key <digest>
```

![The co-signed list](images/whitelist-cosign.png)

## 5. Both check the result

Ask the node about one address. Replace the address at the end with one of your list:

```
$token = Get-Content $env:APPDATA\Unigrid\Hedgehog\rest.token
curl.exe -k -H "Authorization: Bearer $token" https://localhost:52884/gridspork/legacy-whitelist/H85NKRD9KEEWJS7wP5QuN2Nb5svXfnKwGK
```

![The address is approved](images/whitelist-check.png)

Keep `approved.txt` for the next change.

## When it does not work

| Message | What to do |
| --- | --- |
| `These addresses hold no funds in the legacy snapshot: …` | Check the addresses that it names, and take them out if they are right |
| `Line … of …approved.txt is not a legacy address: …` | Copy the address on that line again. If it is line 1 and looks right, save the file with the encoding UTF-8 |
| `The node holds no legacy snapshot to check the addresses against …` | The node is still downloading it: wait and try again |
| `The node holds no LEGACY_WHITELIST spork …` | Wait some minutes and try again. Only for the very first list of the network, Anna adds `--first-version` and Ben adds `--first-version LEGACY_WHITELIST` |

![An address without coins is refused](images/whitelist-unfunded.png)
