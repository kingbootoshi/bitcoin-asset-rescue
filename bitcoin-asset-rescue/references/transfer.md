# Check a Bitcoin asset transfer before you sign

This is a review checklist, not a transaction builder. Use an asset-aware wallet that supports your hardware, network and asset type. Sparrow can inspect and sign a compatible transaction. Its BTC amounts alone cannot prove asset routing. If you cannot independently check the proposed transaction, stop before signing.

## 1. Choose a destination you control

Prefer a separate updated hardware wallet with a fresh seed generated on that device. Back it up offline and verify the backup using the device's own process. Restoring the old words on another device does not create a fresh wallet. Never erase the only working signer to create a destination.

Verify the network and full receive address on the receiving device. Check that your wallet can manage the asset there. Keep protected assets separate from ordinary BTC. Record both destinations privately. Never take an address from a helper, clipboard history or an old transaction. A temporary software wallet adds online theft risk and a second transfer. Do not make it the default.

## 2. Pick exact coins, not a BTC balance

A UTXO is one unspent Bitcoin output. Identify it by transaction ID and output number (`txid:vout`, counting from zero). It must be spent as a whole. Use coin control to select exact outputs. Freeze or exclude every other output. Never assume a large output, change, or a `bc1q` address contains only plain BTC.

- Recheck the chain tip, pending spends and every input immediately before signing. Compare two synced asset indexes at the same height, preferably including your own `ord` index with sat and Rune data. Inspect the output and each inscription's current location. Check the actual sat ranges against your rarity rules. Check other token protocols you use separately.
- Record each input in order: value in sats, owner, inscription IDs and offsets, rare sat numbers and offsets, Rune IDs, integer balances and divisibility. An offset counts sats from zero within an output. Include hidden items, spam and multiple inscriptions on one sat. Do not load embedded content.
- Missing ranges, stale data, index disagreement, pending conflicts or unknown tokens mean **locked**, not empty. A spent output showing no assets today does not prove it held none before. For a past loss, trace the prior sat locations through that exact transaction and check historical Rune transfers separately.
- Do one account and one asset type at a time. Batch only what you can verify. Never assign one input to two pending plans. If an output mixes Runes with inscriptions or protected sats, stop for a review that proves both rules together.

## 3. Inscription and rare sat batch

Use a wallet that can preserve this layout. If it sorts or merges outputs automatically, do not sign until the final layout is independently proven.

1. Place protected inputs first. For each, create one output of **exactly the same sat value**, in the same order, to a verified protected address. Keep all items sharing an input together. No fee deductions, inserted payment or change ahead of them.
2. Add only verified plain BTC inputs last. Put plain change last, at the verified BTC destination. Turn off automatic coin selection and fee subtraction from protected outputs. Reject dust or a missing change output unless you explicitly checked and accepted the exact resulting fee.
3. Check the actual transaction, not the wallet's intended layout. Bitcoin assigns ordinal sats in order. Add the values of all preceding inputs to each protected sat's offset. Locate that position in the ordered output values. Subtract the sum of preceding output values for its new offset. A position at or beyond the total output value goes to fees. Check **every** ID and rare sat. Require the expected destination and unchanged offset for this layout.

**Practice only:** Protected inputs of 800 and 1,200 sats, then 10,000 plain sats. Outputs of 800 and 1,200 protected sats, then 9,000 plain sats. Fee: 1,000 plain sats. Offset 17 in input two lands at position 817, still offset 17 in output two. If output one shrinks to 799, its last sat crosses the boundary. Reject the draft even if the total fee looks fine.

## 4. Separate Rune batch

Runes use transaction rules, not the position of a sat. Use a Rune-aware builder and independently decode the proposed allocation with a compatible `ord` implementation. Check all Rune IDs, including balances you did not intend to move.

- For a whole-balance transfer **without a runestone**, all input Runes go to the first non-`OP_RETURN` output. Require that output to be your verified Rune destination, never ordinary change. Keep the full Rune input sat value there and pay fees from separate plain BTC. Do not use this layout to split balances.
- With a runestone, verify each allocation instruction (edict), output number and remaining balance destination (pointer or default). Reject unexpected minting, burns, unknown messages or a malformed runestone (cenotaph). A cenotaph burns input Runes. Do not assume one Rune input maps to one Rune output.
- Sum raw units per Rune ID before and after. Require full conservation at the intended addresses, none on plain change. If the preview cannot show this, stop. A hardware screen showing BTC amounts cannot verify Rune balances.

## 5. Fees, signing and receipt

1. Check a current fee estimate in sats per virtual byte. Multiply by estimated signed size and round up. The exact fee is total input sats minus total output sats. Require plain inputs minus plain change to equal that fee. If short, use a separate verified plain coin under your control. Never top up a suspected compromised address. If the wallet cannot sign all funding inputs, stop. Do not improvise a mixed-account transaction.
2. Open the partially signed Bitcoin transaction (PSBT) in the matching Sparrow wallet. Compare every input, output, order, full address, value, change and fee against the private plan. Confirm Sparrow recognizes every required signing path. A missing path is a reason to revisit account discovery, not to sign repeatedly.
3. Only the holder signs. Check the hardware screen against the independent plan. Reject blind approvals, unexpected outputs, unsupported policies or signature modes other than the expected standard `ALL` or Taproot `DEFAULT`. If the device cannot show enough detail, stop. Never send the PSBT or final file to a helper.
4. Saving a signed file is not proof of broadcast. Anyone with a fully signed transaction can publish it. Keep it private. Independently decode the final transaction again, verify signatures with trusted wallet software and repeat the asset checks. If anything changed, stop. The holder chooses whether to broadcast through a trusted node or wallet. Do not broadcast competing drafts.
5. Check the exact transaction ID, its inputs and any conflicting spends. A high fee or turning off replacement signaling cannot guarantee confirmation. Recheck the full layout for any fee bump. Never spend an asset output to speed up a parent transaction without a fresh asset review.
6. After mining, compare block hash and transaction ID with an independent source. Wait for asset indexes to reach that block. Verify every ID, sat offset, rare sat, Rune balance, output address and unspent status. Wait for enough confirmations for the value involved. Reconcile remaining outputs on both branches before another batch or a plain BTC sweep. Do not reset a device based on a gallery or one account's zero balance.

Sources: [Ordinal assignment](https://docs.ordinals.com/overview.html), [Rune allocation and burns](https://docs.ordinals.com/runes/specification.html), [Sparrow](https://sparrowwallet.com/docs/quick-start.html), [PSBT](https://github.com/bitcoin/bips/blob/master/bip-0174.mediawiki).
