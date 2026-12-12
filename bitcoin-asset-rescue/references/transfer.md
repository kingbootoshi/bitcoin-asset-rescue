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

<a id="inventory"></a>

### Build the inventory locally

Prefer your own synced Bitcoin Core node and two independently operated Ordinals indexes. For your own `ord` server, enable sat and Rune indexing (`--index-sats --index-runes`) and verify inscription indexing is on. Check index capabilities, not just whether the server answers. A server without Rune indexing can give an empty map.

**Optional public checks:** the holder chooses whether to disclose each lookup. A server can link your IP, addresses and coins. Never upload a wallet, descriptor, extended key, PSBT or signed bytes for analysis. Use HTTPS, read-only `GET` and JSON only. Never follow redirects to an unfamiliar host. Never run returned scripts or open inscription content.

| Source | Base URL | What it can check |
|---|---|---|
| Bitcoin, Esplora format | `https://blockstream.info/api` or `https://mempool.space/api` | History, input spends, values, scripts and blocks. Not collectibles. |
| Ordinals, `ord` format | Your own server, `https://ordinals.com` or `https://ordinals.unisat.io` | Indexed asset data. Request `Accept: application/json`. Verify each required field. |

Append these paths to the corresponding base. Replace placeholders locally. Never paste results in chat. Two front ends using the same underlying index count as one source. HTML, a challenge page, a rate limit, missing fields or a failed request mean **unknown**, never “no assets.”

1. **Match the chain.** Bitcoin: `GET /blocks/tip/height` then `/block-height/{height}`. Ord: `/r/blockheight` then `/r/blockhash/{height}`. Require the same current mainnet height and hash before comparing current outputs. Repeat at the end. If a block arrived, refresh affected records against the new tip. An older common block does not prove a coin is still unspent.
2. **For each known address**, read Bitcoin `/address/{address}`. Save `chain_stats` and `mempool_stats` privately. Read `/address/{address}/txs/chain`, then `/address/{address}/txs/chain/{last_txid}` using the last ID on each full page of 25. Continue to a short page. Deduplicate and match `chain_stats.tx_count`. Read `/address/{address}/txs/mempool` separately. It stops at 50. If capped or counts disagree, resolve with your own node. Don't use the first history page as the inventory.
3. **Reconcile.** Match received `vout` scripts and spent `vin[].prevout` scripts to your local address list. Record every created outpoint and the input that spent it. Compare the remainder with `/address/{address}/utxo`. Check pending spends too. Exclude pending inputs and unconfirmed receipts from a new draft. A pending spend may hide a confirmed coin from the current list.
4. **For every candidate, including fee coins**, read Bitcoin `/tx/{txid}` and `/tx/{txid}/outspend/{vout}`. Require a confirmed parent, matching output number, `value` in sats, exact `scriptpubkey` bytes and `spent: false`. Verify ownership locally. Check again just before signing and submission. If sources disagree, do not use that coin.
5. **Find assets.** On both Ordinals indexes read `/output/{txid}:{vout}`. Match `outpoint`, address or decoded script, and integer `value`. Require `indexed: true`, `spent: false`, complete `inscriptions`, `runes` and ordered `sat_ranges`. Compare the full sets, quantities and ranges. Never substitute gallery names or collection floors.
6. **Locate every inscription.** For each ID read `/r/inscription/{id}`. Match its `id` and `satpoint` (`txid:vout:offset`) to this output. Require `0 <= offset < value`. Derive its sat number from the ranges below. Compare with the indexed sat number where available. Record every ID even when offsets repeat. If a location changed, refresh the whole input.
7. **Identify Runes.** For every Rune name in `runes`, resolve its canonical `block:transaction-index` ID using the index’s `/rune/{name}` JSON record. Cross-check name, ID, raw `amount` and `divisibility` on both indexes. Use lossless integer parsing, not floating point or rounded display amounts. Missing support means unresolved.

Keep one private line per outpoint:

`outpoint | account/branch | confirmed value | locking script | pending spender | ID:offset pairs | ordered sat ranges | protected intervals | Rune ID:units:divisibility | other assets | classification | checked block`

<a id="ranges"></a>

### Find Block 9 even when the inscription list is empty

The first ten blocks each issued 5,000,000,000 sats. Counting from zero, Block 9 covers **[45,000,000,000, 50,000,000,000)**. Include the first number, exclude the last. This is a collector rule, not a standard rarity label. Do not rely on a “common” badge.

Treat each returned pair `[start,end)` as a run of sat numbers in **output order**. Never sort by sat number. Reject missing, overlapping or invalid ranges. Their lengths must add up to the coin's exact value. With `base` initially zero, for each pair:

1. For an inscription offset `o` in `[base, base + end - start)`, its sat number is `start + o - base`.
2. Set `lo = max(start, 45000000000)` and `hi = min(end, 50000000000)`. If `lo < hi`, protect offsets `[base + lo - start, base + hi - start)`.
3. Repeat for each other protected interval. For a specific rare sat `n`, use `[n,n+1)`. Then increase `base` by `end - start`.

Example: after 600 sats, a range `[44999999998,45000000003)` contains three Block 9 sats at offsets 602 through 604. Protect the **entire coin**, even without an inscription.

Also check the holder's other sat rules, including block-first sats, vintage ranges and custom lists. For standard uncommon or rarer sats, test whether a range contains a block's first issued sat using the [ordinal subsidy schedule](https://docs.ordinals.com/overview.html). Do not assume all blocks have the initial subsidy. If the requested rules cannot be checked, do not classify the coin as plain.

**Decision:** any inscription or protected range means preserve the entire coin. Runes alone require the separate Rune procedure. Mixed protocols require joint verification, not separate spends of the same input. Incomplete data means locked. Only a fully checked negative result across all relevant protocols qualifies as plain BTC.

## 3. Inscription and rare sat batch

Use a wallet that can preserve this layout. If it sorts or merges outputs automatically, do not sign until the final layout is independently proven.

1. Place protected inputs first. For each, create one output of **exactly the same sat value**, in the same order, to a verified protected address. Keep all items sharing an input together. No fee deductions, inserted payment or change ahead of them.
2. Add only verified plain BTC inputs last. Put plain change last, at the verified BTC destination. Turn off automatic coin selection and fee subtraction from protected outputs. Reject dust or a missing change output unless you explicitly checked and accepted the exact resulting fee.
3. Check the actual transaction, not the wallet's intended layout. Bitcoin assigns ordinal sats in order. Add the values of all preceding inputs to each protected sat's offset. Locate that position in the ordered output values. Subtract the sum of preceding output values for its new offset. A position at or beyond the total output value goes to fees. Check **every** ID and rare sat. Require the expected destination and unchanged offset for this layout.

**Practice only:** Protected inputs of 800 and 1,200 sats, then 10,000 plain sats. Outputs of 800 and 1,200 protected sats, then 9,000 plain sats. Fee: 1,000 plain sats. Offset 17 in input two lands at position 817, still offset 17 in output two. If output one shrinks to 799, its last sat crosses the boundary. Reject the draft even if the total fee looks fine.

<a id="proof"></a>

### Prove the fee boundary twice

In the asset wallet's manual input view, select the protected outpoints in worksheet order. Add the checked fee coin last. Set each protected recipient and exact amount, then the plain change recipient. Export an **unsigned PSBT** without auto-send. If the wallet cannot preserve that order, inspect a draft from a compatible builder instead. Do not try to fix it by dragging items in a gallery.

Before signing, decode the PSBT locally. After signing, decode the final transaction independently. Use a trusted local wallet or your own Bitcoin Core RPCs `decodepsbt` and `decoderawtransaction`. Never submit the files to a decoder website. Read `vin` and `vout` in their actual order. Get input values and scripts from the verified parent outputs, not from the draft's claims. Convert BTC fields to exact integer sats without rounding.

Require the exact ordered outpoints, output scripts and amounts on your private plan. Reject duplicates, extra inputs, added data outputs, unexpected change or any different script. Check the whole protected prefix, not just the first inscription. With equal input and output lengths in sats for each protected pair, **every sat inside each pair keeps its offset**. That includes undisplayed inscriptions and entire rare ranges. This proof does not apply to Rune allocation.

**Offline practice, not a wallet scanner.** This Python 3 example checks the ordered amounts for that layout. It reads no files and uses no network. The first list contains protected input values. The second contains verified plain input values. The third contains all decoded outputs, including one plain change output. The last number is the exact fee you approved. The example deliberately requires change. It cannot check ownership, scripts, asset classification or signatures.

```python
def preserves_prefix(protected, plain, outputs, approved_fee):
    amounts = protected + plain + outputs + [approved_fee]
    if not protected or not plain or any(type(n) is not int or n <= 0 for n in amounts):
        return False
    return (len(outputs) == len(protected) + 1
            and outputs[:-1] == protected
            and sum(plain) - outputs[-1] == approved_fee)

assert preserves_prefix([800, 1200], [10000], [800, 1200, 9000], 1000)
assert not preserves_prefix([800, 1200], [10000], [799, 1200, 9001], 1000)
assert not preserves_prefix([800, 1200], [10000], [1200, 800, 9000], 1000)
assert not preserves_prefix([800], [500], [700, 100], 500)
assert not preserves_prefix([800], [1000], [800, 400], 500)
```

**Fee loss example:** with an 800-sat protected input then 500 plain sats, a single 750-sat output leaves positions 750 through 1,299 for miners. The last 50 protected sats are lost to fees. Reject it. A correct address and an acceptable fee rate do not fix the layout.

## 4. Separate Rune batch

Runes use transaction rules, not the position of a sat. Use a Rune-aware builder and independently decode the proposed allocation with a compatible `ord` implementation. Check all Rune IDs, including balances you did not intend to move.

- For a whole-balance transfer **without a runestone**, all input Runes go to the first non-`OP_RETURN` output. Require that output to be your verified Rune destination, never ordinary change. Keep the full Rune input sat value there and pay fees from separate plain BTC. Do not use this layout to split balances.
- With a runestone, verify each allocation instruction (edict), output number and remaining balance destination (pointer or default). Reject unexpected minting, burns, unknown messages or a malformed runestone (cenotaph). A cenotaph burns input Runes. Do not assume one Rune input maps to one Rune output.
- Sum raw units per Rune ID before and after. Require full conservation at the intended addresses, none on plain change. If the preview cannot show this, stop. A hardware screen showing BTC amounts cannot verify Rune balances.

**Whole-balance example:** Rune inputs of 700 and 900 sats carry 30 and 12 raw units of the same Rune. A plain input adds 4,000 sats. With no data output or runestone, require output zero to hold 1,600 sats at the verified Rune address. Put 3,500 sats of plain change second. Fee: 500 sats. Expect all 42 units on output zero. Reversing the outputs sends the Runes to change despite an identical fee. Repeat the sum for every other Rune ID. If the wallet wants a partial transfer, stop and use a separately verified allocation plan.

## 5. Fee budget and Sparrow signing

Check `GET https://mempool.space/api/v1/fees/recommended` (`fastestFee` in sat/vB) against your node's estimate. It is a quote, not a deadline. For example, 250 virtual bytes at 6 sat/vB needs 1,500 plain sats. Reserve enough for non-dust change and agree on a maximum fee before signing. If plain change would be too small, select a different plain coin and rebuild. Never shrink a protected output. After signing, calculate the actual rate using the decoded `vsize`, not file size.

1. Check a current fee estimate in sats per virtual byte. Multiply by estimated signed size and round up. The exact fee is total input sats minus total output sats. Require plain inputs minus plain change to equal that fee. If short, use a separate verified plain coin under your control. Never top up a suspected compromised address. If the wallet cannot sign all funding inputs, stop. Do not improvise a mixed-account transaction.
2. Open the partially signed Bitcoin transaction (PSBT) in the matching Sparrow wallet. Compare every input, output, order, full address, value, change and fee against the private plan. Confirm Sparrow recognizes every required signing path. A missing path is a reason to revisit account discovery, not to sign repeatedly.

   In Sparrow, use **File → Open Transaction → File** for the compatible PSBT. Check the selected wallet tab. Inspect the inputs and outputs against the plan, including every fee input. If a path is missing, return to [account discovery](../SKILL.md#3-map-all-accounts-in-sparrow), apply the gap change, wait for sync and reopen the draft. Do not change accounts or paths to make a warning disappear.

   **Finalize Transaction for Signing** locks the proposed layout in Sparrow. It is not a signature. **Sign** requests approval on the device. **Save Transaction** may save an incomplete draft. Use **Save Final Transaction** when available. Labels vary by version. Confirm that you opened the current file, not an earlier signed draft.

3. Only the holder signs. Check the hardware screen against the independent plan. Reject blind approvals, unexpected outputs, unsupported policies or signature modes other than the expected standard `ALL` or Taproot `DEFAULT`. If the device cannot show enough detail, stop. Never send the PSBT or final file to a helper.

   For standard Taproot and native SegWit, inspect each input's final witness. Missing witness data means incomplete. Presence alone is not validity. Verify the expected signing policy and signatures locally. For an unsubmitted final transaction, your own synced Bitcoin Core's `testmempoolaccept` accepts an array containing one raw hex string. This local check does not broadcast. Require `allowed: true` before proceeding through this check. Investigate rejection or missing inputs. Never paste signed bytes into online tools or shell history. Node acceptance does **not** check collectibles.

4. Saving a signed file is not proof of broadcast. Anyone with a fully signed transaction can publish it. Keep it private. Independently decode the final transaction again, verify signatures with trusted wallet software and repeat the asset checks. If anything changed, stop. The holder chooses whether to broadcast through a trusted node or wallet. Do not broadcast competing drafts.

<a id="receipt"></a>

## 6. Track the spend and prove receipt

Keep the approved final bytes and locally computed transaction ID private until the holder chooses to submit. The ID alone does not commit to SegWit witness data. Never post the signed file to a group or support ticket.

| What you see | What to check next |
|---|---|
| Submission timed out or returned an error | Do not assume failure. Check `/tx/{id}/status` and every input's `/tx/{parent}/outspend/{vout}` on your node or independent Esplora sources. A missing result is not proof that nothing was sent. |
| Seen but unconfirmed | Compare `/tx/{id}/hex` with the approved final bytes locally. Require each outspend to name that same ID and expected input index. Check again after each block. A node only knows its own mempool. |
| Different spender, disappearance or conflicting sources | Stop dependent actions. Record the competing ID privately. Inspect both transactions and the confirmed chain. Do not automatically resend, replace or deposit funds. |
| Confirmed | Match `block_height` and `block_hash` from `/tx/{id}/status` with `/block-height/{height}`. Confirm the tip still includes that block. Confirmations equal `tip - height + 1`. If the hash changes, reopen the check. |
| Confirmed but the asset index is behind | Report **Bitcoin confirmed, assets unverified**. Wait for both indexes to cover the block on the same chain. Do not send again. |

Repeat the inventory procedure on **every new output**, including change. Match each expected `txid:vout:offset` to the ID, actual sat number and verified script. Compare protected sat intervals in order, allowing adjacent ranges to be represented as one. Match raw units by Rune ID. Require no unexpected assets on plain change. Check `/tx/{id}/outspends` for onward spends. Trace any further move before claiming custody. If only some items match, list the unresolved items privately.

No fee or replacement setting guarantees confirmation. A fee bump is a new draft. Repeat all checks and get fresh approval. Never use protected change for a child fee payment.

Before another batch, reconcile remaining coins across both branches. Exclude pending or previously reserved inputs. Before spending remaining BTC, reclassify every coin from scratch. Keep the old device intact until all accounts and receipts reconcile.

Sources: [Esplora endpoints](https://github.com/Blockstream/esplora/blob/master/API.md), [mempool.space fees](https://mempool.space/docs/api/rest), [Ordinals JSON API](https://docs.ordinals.com/guides/api.html), [inscription locations](https://docs.ordinals.com/inscriptions/recursion.html), [ordinal assignment](https://docs.ordinals.com/overview.html), [Rune allocation and burns](https://docs.ordinals.com/runes/specification.html), [Sparrow](https://sparrowwallet.com/docs/quick-start.html), [PSBT](https://github.com/bitcoin/bips/blob/master/bip-0174.mediawiki), [Bitcoin Core RPCs](https://bitcoincore.org/en/doc/).
