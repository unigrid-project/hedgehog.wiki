# Setting the maximum supply

The *maximum supply* is a ceiling for minting: a node refuses a new mint when the mints still to be made would
add up to more. Do the steps of [Board guides for Windows](Board-guides-for-Windows#get-ready-once) first.

## How it works

- The setting is one number, in coins. A new number **replaces** the old one.
- Coins that exist already are not counted in the sum. Neither are mints to old addresses up to the last block of
  the snapshot. Every mint to a `0x` address is counted, also when its date has passed.
- Changing the number mints nothing and takes no coins away.

## Before you start

- [ ] The board agreed on the number in writing, with every zero counted
- [ ] It is clear who proposes and who co-signs, and both are at their computers

## 1. Anna proposes the number

Write it without spaces or commas. This sets it to 2.5 billion:

```
.\hedgehog cli gridspork-set mint-supply -D 2500000000 --key-file $HOME\Hedgehog\board.key
```

The command signs at once. It shows the stored and the proposed number:

![The proposed maximum supply](images/supply-propose.png)

[Copy the **digest**](Board-guides-for-Windows#good-to-know) and send it to Ben. If the number is wrong, propose the
right one: the new proposal replaces the first and has a new digest.

## 2. Ben checks the proposal

```
.\hedgehog cli gridspork-pending
```

![The waiting proposal](images/supply-pending.png)

It can take some minutes until the proposal reaches Ben's node. Until then the answer is
`No sporks await a co-signature`.

- [ ] `type` is `MINT_SUPPLY`
- [ ] `maxSupply` is the agreed number, digit by digit
- [ ] The digest is the one that Anna sent

## 3. Ben co-signs

**The command signs at once and does not ask again.** Replace `<digest>` with the digest:

```
.\hedgehog cli gridspork-cosign --key-file $HOME\Hedgehog\board.key <digest>
```

![The co-signed maximum supply](images/supply-cosign.png)

## 4. Both check the result

```
.\hedgehog cli gridspork-get mint-supply
```

`maxSupply` under `data` is the new number, and `counting` is `true`. From now on a mint above it is refused:

![A mint above the maximum supply is refused](images/supply-limit.png)

The messages that every guide shares are in
[Board guides for Windows](Board-guides-for-Windows#good-to-know).
