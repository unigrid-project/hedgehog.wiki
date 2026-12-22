# Replacing a board key

When a board member loses their key, leaves the board, or suspects that someone else has the key, the board
switches the key off and adds a new one. Do the steps of
[Board guides for Windows](Board-guides-for-Windows#get-ready-once) first.

> This is the most far-reaching thing that the board can do. Do it on a call with everyone who takes part, and
> have someone who knows the [technical page](Changing-the-board-keys) at hand.

## How it works

The change is a file, `change.json`, that goes from member to member. Each approves it with their own key. It
needs the approval of **more than half of the keys active today**, so 3 of 4, and of **every new key**.

A setting that the old key signed stops counting when the key is switched off. That is why the settings are
signed again *first*, with keys that stay.

In this example the key of Dan is lost. Anna, Ben and Carol approve the change, and Erin joins with a new key.

## Before you start

- [ ] Erin made a key with step 4 of [Board guides for Windows](Board-guides-for-Windows#4-put-your-board-key-in-the-folder)
- [ ] Erin gave Anna the new **public** key, and read its first and last characters aloud on the call
- [ ] The board knows the **public** key that is to be switched off
- [ ] No other change is waiting: `.\hedgehog cli gridspork-pending` answers `No sporks await a co-signature`

## 1. Sign the settings again

Anna signs every setting again, unchanged:

```
.\hedgehog cli gridspork-renew --key-file $HOME\Hedgehog\board.key
$waiting = $null; $waiting = .\hedgehog cli gridspork-pending | Out-String | ConvertFrom-Json
$waiting | ForEach-Object { "$($_.type) $($_.digest)" }
$waiting.digest -join " " | Set-Clipboard
```

![The renewed settings and their digests](images/keys-renew.png)

Now all digests are copied, and Anna pastes them into a message to Ben. It can take some minutes until the proposals
reach Ben's node. Ben then checks that nothing in the settings changes. Ben runs **only these lines, and not
`gridspork-renew`**:

```
$waiting = $null; $waiting = .\hedgehog cli gridspork-pending | Out-String | ConvertFrom-Json
function Lines($data) { ($data | ConvertTo-Json -Depth 9) -split "\r?\n" | ForEach-Object { $_.Trim(" ,") } | Sort-Object }
foreach ($one in $waiting) {
    $name = $one.type.ToLower().Replace("_", "-")
    $held = $null; $held = .\hedgehog cli gridspork-get $name | Out-String | ConvertFrom-Json
    $same = $held -and !(Compare-Object @(Lines $held.data) @(Lines $one.data))
    "$name unchanged: $same, digest $($one.digest)"
}
```

![Every renewed setting is unchanged](images/keys-renew-check.png)

- [ ] Every line reads `unchanged: True`
- [ ] The digests are the ones that Anna sent, and there are no others

Ben co-signs all of them in one go, with a space between the digests:

```
.\hedgehog cli gridspork-cosign --key-file $HOME\Hedgehog\board.key <digest> <digest> <digest>
```

![The co-signed settings](images/keys-renew-cosign.png)

There is one `Co-signed` for each digest.

## 2. Anna writes the change

Paste the public keys between the quotation marks:

```
Copy-Item $env:APPDATA\Unigrid\Hedgehog\spork.db spork-copy.db
$add = "<public key of Erin>"
$remove = "<public key of Dan>"
.\hedgehog util board-keys propose --spork-db $HOME\Hedgehog\spork-copy.db --activate $add --deactivate $remove --output $HOME\Hedgehog\change.json
```

![The change, with the keys before and after it](images/keys-propose.png)

`before:` lists the keys of today and `after:` those that will be active. The new key is under `after:` only, and
the lost one under `before:` only.

If a key is wrong, or the answer is `--output … exists and is not overwritten`, delete the old file with
`Remove-Item $HOME\Hedgehog\change.json` and run the lines again. Approvals of the old file do not count for the new
one.

## 3. Anna, Ben, Carol and Erin approve it

One after the other, never at the same time. Anna starts with the file from step 2. Each of the others saves the
file of the one before in their `Hedgehog` folder, under exactly the name `change.json` and in place of any older one,
and runs:

```
Copy-Item $env:APPDATA\Unigrid\Hedgehog\spork.db spork-copy.db
.\hedgehog util board-keys approve $HOME\Hedgehog\change.json --spork-db $HOME\Hedgehog\spork-copy.db --key-file $HOME\Hedgehog\board.key
```

The command approves at once and does not ask. **Check the answer before you send the file on:** the key of Erin is
under `after:` only, the key of Dan is under `before:` only, and every other key is under both. If anything is wrong,
do not send the file; delete it and tell the others. Your approval is only in that file.

If all is right, send your `change.json` to the next member. It holds no secret. After the last one, both lines at the
end are complete:

![The change with all of its approvals](images/keys-approve.png)

- [ ] The keys under `after:` are the right ones
- [ ] `approvals: 3 of the 3 that the keys before it need`
- [ ] `added keys that approved it: 1 of 1`

## 4. Anna sends the change to the network

Anna saves the finished file in the `Hedgehog` folder **in place of the older `change.json`**. The name must be exactly
`change.json`, not `change (1).json`. The first change ever needs `--first-version`; leave it out when the board has
changed its keys before.

```
.\hedgehog cli gridspork-set board-keys -D $HOME\Hedgehog\change.json --first-version --key-file $HOME\Hedgehog\board.key
$waiting = $null; $waiting = .\hedgehog cli gridspork-pending | Out-String | ConvertFrom-Json
$waiting | ForEach-Object { "$($_.type) $($_.digest)" }
$waiting.digest -join " " | Set-Clipboard
```

![The proposed change and its digest](images/keys-set.png)

If the answer says that the change `switches off keys that signed sporks the node holds`, step 1 is not done yet.

## 5. Erin co-signs

Any member with a key that stays can co-sign. When Erin does it, the new key is proven to work. Leave out
`--first-version BOARD_KEYS` when Anna left out `--first-version`.

Erin first runs `.\hedgehog cli gridspork-pending` until it shows `BOARD_KEYS` with the digest that Anna sent, which can
take some minutes. Then Erin replaces `<digest>` with it:

```
.\hedgehog cli gridspork-cosign --first-version BOARD_KEYS --key-file $HOME\Hedgehog\board.key <digest>
```

![The co-signed change](images/keys-cosign.png)

## 6. Everyone checks the result

```
$keys = .\hedgehog cli gridspork-get board-keys | Out-String | ConvertFrom-Json
$keys.active | ForEach-Object { $_.Substring(0, 16) }
$keys.inactive | ForEach-Object { $_.Substring(0, 16) }
```

![The first characters of the active keys, and of the one switched off](images/keys-check.png)

The keys that are active come first, and the switched-off one last, each with its first 16 characters.

Destroy every copy of the old private key: together with other old keys it could still mislead a new node.
