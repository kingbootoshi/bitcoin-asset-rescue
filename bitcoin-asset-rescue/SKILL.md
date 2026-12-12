---
name: bitcoin-asset-rescue
description: Guide a read-only Bitcoin wallet audit after a suspected Ledger Taproot incident. Check Xverse and Sparrow account coverage, inscriptions, Runes, rare sats and fee safety. Never sign or broadcast.
---

# Bitcoin asset rescue

Use this as a checklist with the holder, not as a wallet. Give one step at a time. Start with immediate risks. Do not declare a wallet safe. The holder operates all wallet software. Never connect to hardware, inspect local wallet files, request screenshots or send an address to a service. Do not construct, sign or broadcast transactions. Never ask for secrets, public keys, addresses or transaction files. Use anonymous account labels and yes/no answers only. Keep the detailed worksheet on the holder's machine, outside chat and Git.

## 1. Stop accidental loss

Ask: **Is there an outgoing transaction you don't recognize?**

- If yes, have the holder record the ID and time privately. From a trusted device, check the actual inputs, recipients, change, fee and confirmation state using a trusted node. A wallet label is not proof of theft. A transaction can spend several coins and return change. Verify asset locations separately. Treat unexplained spends as urgent. Do not deposit more BTC into a suspect account or try a competing spend from a generic wallet.
- If the seed may have been disclosed, treat every account derived from it as at risk. Use a clean device and independent new hardware destination. Contact the manufacturer through its own site. Never type recovery words into a computer, chat, support page or wallet extension. Reject messages, contracts or transactions offered as proof of ownership.
- Stop routine spending, consolidation and Send Max. Do not wipe anything. Disconnect untrusted apps. Continue with read-only checks. For active theft, get qualified hands-on help through independently verified channels in parallel. Don't wait for a perfect inventory before flagging an urgent loss.

## 2. Identify the signer, not just the app

Ask which hardware models and wallet apps were used. Have the holder check the installed Bitcoin app version on each device, separately from firmware and the desktop app. Check current model-specific guidance at Ledger Support before any signing. If current guidance is unavailable, continue inventory only. Do not downgrade or sideload software.

Use [Ledger’s advisory](https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot) and [account checklist](https://support.ledger.com/article/Do-I-have-a-Taproot-account-How-to-check). As of 2026-12-11:

- One send, swap or sale before Bitcoin app `2.6.0` puts the whole Ledger Taproot account in scope. A send with unknown version counts. Updating does not clear prior exposure. Do not count signatures to declare safety.
- A fully checked receive-only account is outside this advisory. An incomplete scan is unknown. The advisory excludes the recovery phrase and non-Taproot accounts. Other security risks still apply.
- Nano S Plus, Nano X, Gen5, Flex and Stax: update via Ledger Wallet to Bitcoin app `2.6.0` or newer before signing. Update OS first if needed. Original Nano S cannot update to that version. Any send counts. Follow Ledger’s urgent Native SegWit migration instructions and retire that Taproot account.
- For affected accounts, move protected assets first with an Ordinals-aware wallet to a new seed generated on updated hardware. Move remaining plain BTC last. Never reset the source to create the destination.

Separate Xverse software accounts from Ledger-linked accounts. In Xverse, switch through **every** account. Note the BTC payment and Ordinals receive addresses privately. Compare them with known deposit records. Include old accounts, hidden assets and any addresses used in Sparrow or other apps. The same hardware account may appear under several names. Two devices restored from the same seed are not independent. A new address is not a new account.

[Xverse documents](https://support.xverse.app/hc/en-us/articles/17898446492557-Why-You-Should-Avoid-Using-Xverse-and-Ledger-Live-on-the-Same-Ledger-Device) that additional account labels can advance the address index rather than the hardened account number. Check actual paths locally. Do not assume another Xverse label isolates funds from an affected account.

Flag any Taproot account that signed under an affected version, or whose history is uncertain. Check every address in it. Count outgoing transactions and spent inputs separately. One transaction may consume many inputs. Neither count measures past software versions or proves a key leaked. An address with no spends does not clear sibling addresses. A receive-only history for the entire account is stronger evidence, not a guarantee against unrelated risks.

## 3. Map all accounts in Sparrow

For standard single-signature wallets only. For multisig, custom scripts, missing signers or unusual paths, preserve the original policy and get specialist help. Do not recreate those as single-signature wallets.

1. Download Sparrow from its official site and verify the download. Use a private node or trusted private Electrum server for history. A public server can link your addresses. Offline mode can inspect a draft but cannot refresh history. Keep the holder's setup local. Do not paste an extended public key into a website.
2. Start with one device and one original wallet context at a time. Include each previously used passphrase wallet, without telling anyone its passphrase. Use an existing matching hardware wallet entry or **File → New Wallet → Connected Hardware Wallet → Scan**. Select the original script type and account path, not the default by habit. Open the Bitcoin app on the unlocked Ledger when needed. Approve only expected public account export on your own device. Never choose software seed import. Save with **Apply**.
3. Match the hardware fingerprint, account path, script type and a full known address locally. Compare a receive address on the device where supported. A label, fingerprint alone or similar suffix is not enough. If they differ, stop. Check the wallet context, account number and script type. Don't guess.
4. Repeat **Settings → Add Account** for each known account. Check distinct script families. Standard mainnet examples: Taproot `m/86'/0'/a'`, native SegWit `m/84'/0'/a'`, nested SegWit `m/49'/0'/a'`, legacy `m/44'/0'/a'`. Here `a` is the actual account index. Confirm against the original wallet. These examples are not a list of all possible paths. Sparrow's automatic discovery is limited. Its upstream code notes a ten-account window and no automatic account discovery on the Bitcoin Core connection. Manually check known accounts beyond gaps.
5. In **Addresses**, inspect both receive (`/0/i`) and change (`/1/i`) branches. `i` is an address index, not an account. Look for previously used addresses even if empty now. Compare with prior payment records and wallet exports locally. Include any old high-index addresses, even after long unused stretches.
6. If a known address is missing, open **Settings → Advanced → Gap Limit**. Raise it enough to cover the largest known unused stretch plus a margin. Choose **Close → Apply**, reconnect to the trusted server and wait for history to finish. For example, a known index 150 after a long gap may need a limit of 200. This is an example, not a universal setting. Check the actual address appears. Repeat for each account and both branches. More address lookahead cannot discover another account or seed.
7. Review **Transactions** and **UTXOs**. Match every expected receive and change address and each proposed signing input before starting a long hardware signing session. If an address is still missing, stop. Check sync, server coverage, script, path, account and device. Don't sign a partial set and assume it covers the rest.

**Prove coverage before you ask for a signature.** Build two local lists. First, list every known deposit, change output and proposed input from the original apps and records. Second, list what Sparrow found after syncing. Match full scripts and outpoints, not labels. For every difference, explain the spend or find the missing address. Confirm that each input belongs to the expected signer, including fee inputs. A watch-only match alone does not prove the device can sign. If the lists differ, report the gap. Never report “all accounts checked” based on the first wallet tab.

## 4. Record coverage before deciding

Use one private row per account and branch:

`local label | script | account | branch | checked index range | highest known index | missing addresses | tip height/time | spent inputs | pending spends | unspent outputs | asset checks | next action`

Reconcile all pages of confirmed history and pending spends. Account for received outputs as spent or still unspent at the same block. Deduplicate by output, not wallet name. Record any sync errors, unsupported accounts or unknown gaps as **unverified**. No finite gap scan proves there are no undisclosed paths. A blank gallery or an unavailable index is not a zero balance.

## 5. Protect assets and verify receipt

Read [the full transfer procedure](references/transfer.md) before classifying **any** coin as plain. Walk through it in order. The holder runs the checks locally. Never send their data to an explorer yourself.

| Stage | Evidence the holder must check privately | If missing |
|---|---|---|
| Inventory | Both branches, complete history, live outspends, two synced indexes, all IDs, Rune units and sat ranges | Lock unknown coins, including fee candidates |
| Draft | Ordered inputs and outputs, verified scripts, full protected values, Block 9 and other protected ranges, Rune allocation, plain fee budget | Reject the draft |
| Signed | Every input signed, final bytes decoded and checked again, local validation | Do not submit |
| Pending | Exact transaction seen, every input points to that spend, no conflicting report | Investigate, never auto-retry |
| Mined | Matching block hash, confirmations, every asset verified at its new location, remainder reconciled | Report receipt unverified |

Ask one question at each stage: “Did every check pass locally?” On “no” or “unsure”, explain the failed check and stop that batch. A different batch can proceed only with independently verified, disjoint inputs. Recheck after every edit. Move ordinary BTC last. Never infer safety from a gallery, a saved file or a fee estimate.

Report only: **coverage checked, gaps remaining, immediate risk, next holder action**. No addresses, paths tied to a person, amounts or transaction IDs in shared reports. If blocked, name the missing evidence and stop. Never ask someone to send assets to you.

Sources: [Ledger Support](https://support.ledger.com/), [Xverse Support](https://support.xverse.app/), [Sparrow hardware and accounts](https://sparrowwallet.com/docs/connected-wallet.html), [Sparrow gap limit](https://sparrowwallet.com/docs/faq.html), [discovery limits](https://github.com/sparrowwallet/sparrow/blob/master/src/main/java/com/sparrowwallet/sparrow/wallet/SettingsController.java), [BIP86](https://github.com/bitcoin/bips/blob/master/bip-0086.mediawiki).
