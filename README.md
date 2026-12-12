# Bitcoin asset rescue: Ledger Taproot

**Start with [Ledger’s account checklist](https://support.ledger.com/article/Do-I-have-a-Taproot-account-How-to-check).** Check every Ledger-backed account, even if you normally use Xverse or Sparrow. Do not send BTC until you know which coins hold assets.

## Who needs to act?

[Ledger’s December 11, 2026 advisory](https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot) says to move funds from affected accounts promptly. Check for updates before acting.

- **Sent from Taproot before Bitcoin app `2.6.0`, or sent with an unknown version?** Treat the whole account as at risk. Swaps and sales count. An update now does not undo an earlier send.
- **Only received across the entire account?** Ledger excludes it from this issue. Update supported devices before sending. An empty gallery or one unused address is not proof. Ledger also excludes the recovery phrase and non-Taproot accounts from this issue.
- **Unsure which account you used?** Start the audit below. Keep unknowns open. Seeing address reuse does not prove a signing error. Do not rely on a transaction count or blame a wallet interface.

## What to do

1. **Check the hardware.** On Nano S Plus, Nano X, Gen5, Flex and Stax, use Ledger Wallet to update the Bitcoin app to `2.6.0` or newer first. Update the device OS first if required. The original Nano S cannot get this version. Ledger directs affected Nano S holders to move to Native SegWit (`bc1q`) promptly and stop using that Taproot account. Protect collectibles first on every model.
2. **[Audit all accounts and addresses](bitcoin-asset-rescue/SKILL.md).** Match Xverse and Sparrow paths. Find receive and change addresses beyond unused gaps. Check every unspent coin. If there’s an unknown spend, don’t top up the suspect account. Contact Ledger through its official support site.
3. **[Plan and check each transfer](bitcoin-asset-rescue/references/transfer.md).** Move protected assets first with an Ordinals-aware wallet to a fresh seed generated on updated hardware. Keep the old device intact. Verify each receiving address on the receiving hardware. Pay fees with verified plain BTC. Confirm the assets arrived before moving leftover BTC.

**Before opening Send:** [Find assets with Bitcoin and Ordinals APIs](bitcoin-asset-rescue/references/transfer.md#inventory) · [Protect Block 9 and other rare sats](bitcoin-asset-rescue/references/transfer.md#ranges) · [Check which sats pay fees](bitcoin-asset-rescue/references/transfer.md#proof) · [Check confirmation and receipt](bitcoin-asset-rescue/references/transfer.md#receipt).

This skill guides a human. It cannot prevent a wallet from changing a transaction. If you cannot verify every input, output and fee, **do not sign that draft**. No public API is private or guaranteed to be current.

For ordinary BTC, Ledger’s minimum is a different Bitcoin account or a `bc1q` destination. The next address in the affected account is not enough. Do not assume a new Xverse account label means a different hardware account.

## Use or share

- [Community announcement](ANNOUNCEMENT.md) for moderators. Share the official advisory directly. No download is needed to follow it.
- **Manual use:** read the audit and transfer guide in order. No code, installation or wallet connection is required to read them.
- **Optional agent skill:** inspect the files first. Copy the inner `bitcoin-asset-rescue/` directory, including `references/`, to your agent’s skills directory. Ask: “Guide me through a read-only Ledger Taproot audit, one step at a time. Use anonymous labels. Stop before signing.” Keep wallet access disabled. The skill is a checklist, not a scanner or signer.
- **Git:** use the outer folder as the repository root. Publish only the four Markdown files. Never attach real wallet data, screenshots, logs or signed transactions to an issue. Check author identity before committing publicly.

Never type recovery words into a computer, website, chat or support form. Ignore private rescue offers. No helper needs your seed, PIN, extended public keys or wallet files.
