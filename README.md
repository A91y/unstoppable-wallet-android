# Prepaid Links for Unstoppable Wallet

Send private ZEC to anyone, even someone without a wallet, as a code or QR they redeem. Pay with
ZEC or with another coin, such as SOL.

A fork of [Unstoppable Wallet for Android](https://github.com/horizontalsystems/unstoppable-wallet-android),
also open upstream as [PR #10082](https://github.com/horizontalsystems/unstoppable-wallet-android/pull/10082)
(the PR doesn't include this README).

Category: Payments, Finance & Commerce

## 1. Team

- Name: Ayush Agrawal ([@AyushAgr91](https://t.me/AyushAgr91) on Telegram)
- Role: Developer

## 2. Project Description

**What problem does it solve?** Paying someone in crypto needs their address first, and most
people don't have a Zcash wallet. Transparent payments also expose the amount and both parties.

**Who is it for?** Anyone sending money privately: a gift, a payout, a tip, or someone's first ZEC.

**How does it work?** Prepaid Links is a new button on the Wallet tab:

<img src="docs/images/prepaid-links-button.png" alt="The new Prepaid Links button on the Wallet tab" width="360">

1. **Create:** Wallet → Prepaid Links → Create. Enter an amount and an optional message, then pay
   with ZEC, or with another coin through a cross-chain CrossPay (NEAR Intents) swap.
2. **Share:** once paid, the link's code and QR appear on a screen that blocks screenshots.
3. **Redeem:** the receiver scans or pastes it in Redeem and, after 10 confirmations, redeems to
   their wallet or forwards the funds to a Zcash name.

The page tracks each link's live status, keeps Created and Received tabs with invoices and receipts,
and can archive links. Redeem also accepts links from other wallets (ZIP 324 links such as Zodl's,
and Vizor's); Zillions links are recognized and sent back to Zillions.

## 3. Zcash Integration

**How does it use Zcash?** Each link is its own shielded wallet, per
[ZIP 324](https://zips.z.cash/zip-0324): a random 32-byte secret becomes a ZIP 32 account whose
Orchard address holds the funds. The code is a bech32m `zgift` key plus the wallet's birthday.

**Tools, libraries and protocols:** the Zodl Zcash Android SDK as built for Unstoppable
(`GiftCard`, `GiftCardRedeemer`, its gift card tool), ZIP 324, ZIP 32, ZIP 317 fees, bech32m,
Orchard, lightwalletd, the Zcash Name Service, and CrossPay (NEAR Intents).

**What stays private?** Links are funded and redeemed with shielded transactions only, and the
redeem discards its outgoing viewing key. For a ZEC-paid link, amount, sender, receiver and message
stay off chain. For a link paid with another coin, that payment is public on its own chain; only
the ZEC side is shielded. Routes that would pay a transparent address are refused.

**Who can access it?** Whoever holds the code can redeem it, like cash. The code is stored only on
the sender's phone, encrypted. Under a duress PIN, links of hidden accounts aren't shown.

## 4. Testing

**Steps to test the project:**
1. Prepaid Links → Create: 0.0005 ZEC, pay with ZEC, confirm.
2. Watch it go "Confirming 1/10" → "Ready to share" (about 12 minutes), then open it for the code
   and QR.
3. Copy the code, then Redeem → Paste → **Redeem to My Wallet** (or **Send to a Zcash Name**).
4. Open **Received** for the receipt, and **View transaction**.
5. Repeat step 1 paying with SOL; the link is ready after the swap and 10 confirmations.

**Expected results:** the code and QR appear only once the link is paid; after redeeming, the ZEC
reaches the wallet or name and a receipt appears under Received; the sender's link shows
"Redeeming…", then "Redeemed" once mined; opening the code again shows it holds no funds. Unit
tests, detekt and architecture tests pass.

## 5. Project Limitations

**Incomplete features:**
- Links are codes and QRs, not tappable https links; that needs a page on unstoppable.money
  (`docs/prepaid-links-real-links.md`).
- Zillions links aren't redeemed in the app yet (`docs/prepaid-links-other-apps.md`).
- Link keys aren't in the wallet backup. The app warns about it and can redeem a link back to the
  wallet; seed-derived keys are next.
- Paying with another coin works only where CrossPay can pay a shielded address. Android only.

**Known issues:**
- A link is redeemable only after 10 confirmations (about 12 minutes).
- With Tor on, a pending redeem shows only once it's mined.
- The QR uses the app's own link scheme, which Android doesn't verify; scanning inside Redeem is
  the safe path.
- "Redeemed only once mined" hasn't been tested end to end with a funded link yet.
