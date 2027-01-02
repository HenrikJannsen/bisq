# Bisq security advisories

## For users

Security advisories are signed recommendations from Bisq maintainers. In **Settings → General → Security
advisories and exclusion list**, choose whether Bisq pauses affected trades while it waits for your answer,
applies recommendations automatically, or declines them automatically. You can change these choices and
reset previous answers there. **Show current security advisories** displays each advisory’s status, date and
full signing-key fingerprint.

| Type | What applying it can do |
| --- | --- |
| **Software** | Suspend trading or DAO transactions on all versions or below a specified version, or suspend BSQ swaps, API offer taking or XMR payment auto-confirmation. |
| **Trade** | Exclude traders or payment accounts. An affected open trade can go on hold, with its deposit locked until the exclusion ends or arbitration resolves the trade. |
| **Node** | Exclude dispute agents or infrastructure nodes. Traders can still complete an open trade together, but an excluded agent cannot handle its dispute. A mediator exclusion can block acceptance of a mediation result, and an arbitrator exclusion blocks local publication of the delayed payout. Default seed and Bitcoin node changes take effect after restart. Price node changes take effect on the next request if another node is available. |

A pending advisory can already stop new trades and hold open trades for users who chose to pause. An
affected BSQ swap can fail before its signature is sent. Entries about seed, Bitcoin or price nodes leave
trades running while the user decides. The release’s built-in exclusion list is separate. Its trader, offer
and payment account exclusions have their own setting.

See [user decisions](specifications/application/security-advisory-decisions.md) and [advisory
effects](specifications/application/security-advisory-effects.md) for the exact rules.

## For signers

One PGP signature from a key listed for the advisory type is sufficient. Confirm the fingerprint of the
exact signing key or subkey with release maintainers. Coordinate changes before signing, especially when
they can hold trades or suspend dispute handling. Reserve dispute agent exclusions for loss of trust. Agents
who retire can unregister and finish their open cases.

1. **Open the publisher.** Use a current Bisq Desktop release, an accurate clock and a dedicated data
   directory. Reuse that directory for later publications so you can remove its older network copies. Once
   the node has received its initial network data, press **Ctrl + P** or **Alt + P** (**Cmd + P** on macOS)
   and select the advisory type.
2. **Review the full replacement.** Check the current advisory’s date and key. Keep the prefilled entries
   that still apply and review the additions and removals. Each publication replaces the whole advisory of
   that type. For an emergency with no fixed release, use **Suspend trading**. When the fix is available,
   replace that stop with **Suspend trading below version** and specify the fixed release.
3. **Sign outside Bisq.** Select your key, copy the command from your own publisher after reviewing the
   draft, and run it where GnuPG can access your private key. The command signs a hash of the exact draft.
   Paste the full PGP signature output into the publisher and check the reported fingerprint. If the draft
   changes, use its new command and sign again.
4. **Publish and verify.** If another advisory superseded the draft’s base, review the replacement against
   the new current advisory before signing again. After publishing, verify the date, fingerprint and visible
   recommendations on a second compatible node. A local publish confirmation does not confirm receipt.

- **Withdraw** by publishing an empty advisory of the same type. If your selected key signed the current
  advisory, use **Remove this advisory**, sign the generated command and select **Publish removal**.
  **Remove older advisories** only cleans up eligible network copies from your publishing instance.
- **Renew** current advisories and withdrawals before 180 days. After that the network stops distributing
  them, but nodes that already hold them keep them until a newer advisory arrives. Keep trade and node
  entries until the release that carries them in its built-in list is required for trading.
- **Coordinate compatibility and key changes** with release maintainers. Versions through 1.10.13 use the
  legacy filter. Releases that do not recognize a new key or format can continue to use an older advisory.
  PGP expiry and revocation do not remove a key from Bisq. Before a release removes a key, republish its
  current advisories with another authorized key.

See [maintainer procedures](filter-and-deny-list.md#security-advisories) for key enrollment, test-network
practice, publishing to mixed versions and troubleshooting. The [security advisory
specification](specifications/application/security-advisories.md) defines the publication and replacement
rules.
