# Changelog

All notable changes to VeloCDK are documented here.

---

## [1.0.0] — 2026-11-08

First public release.

### Features

- **Redeem codes** that run console commands, with `%player%` substitution
- **Use limits** — finite count or `inf` for unlimited
- **Expiry timers** — `min` / `hour` / `day`
- **One redemption per player**, enforced by UUID and surviving restarts
- **Chat redemption** — typing a code in chat redeems it; the message is never broadcast
- **Usage log** — who redeemed what, and when
- **Three-block `/cdk info`** — details, command list, usage log
- **Colour-coded output** — green for success, red for errors
- **Atomic persistence** to `plugins/VeloCDK/codes.yml`

### Commands

```
/cdk help
/cdk list
/cdk info <code>
/cdk use <code>
/cdk add <code> <commands> <uses>
/cdk set count <code> <number|inf>
/cdk set time <code> <number> <min|hour|day>
/cdk remove <code>
```

### Notes

- Commands need no quotes; separate multiple commands with `;`
- Code names accept `[A-Za-z0-9-]+` only
- Player-facing messages are Simplified Chinese
- Requires Java 21+; supports Minecraft 1.21 – 1.21.11
- Folia is not supported

### Verification

Tested on 11 servers (every Paper 1.21.x build plus Leaf 1.21.11) with 307 assertions and zero
failures, driving real clients that joined, redeemed codes and received items.
