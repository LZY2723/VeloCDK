# VeloCDK

A lightweight, dependency-free **redeem code (CDK)** plugin for **Paper / Spigot 1.21.11**.

Create codes that run console commands, control how many times they can be used, set expiry
timers, and stop the same player from redeeming twice.

> **This repository distributes the compiled plugin.** See [Installation](#installation) to
> download, and [docs](docs/) for detailed usage.

---

## Features

| | |
|---|---|
| **Console-only rewards** | Reward commands always run as console, never as the player — no command-injection exploits |
| **Use limits** | Set a finite redemption count, or `inf` for unlimited |
| **Expiry timers** | Codes expire after `min` / `hour` / `day` |
| **One redemption per player** | Enforced by UUID; survives restarts and name changes |
| **Chat redemption** | Players can type the code directly in chat — the message is intercepted and **never broadcast** |
| **Usage log** | See exactly who redeemed what, and when |
| **Race-free** | Concurrent redemptions are safe (verified: 6 players, 3-use code → exactly 3 successes) |
| **Atomic saves** | Temp file + move; a crash mid-write cannot corrupt `codes.yml` |
| **Tiny** | ~46 KB, no dependencies beyond the server API |

---

## Quick start

1. Download `VeloCDK-1.0.0.jar` from the [Releases](../../releases) page (or from this repository).
2. Put it in your server's `plugins/` folder.
3. Restart the server. The console prints `Welcome!`.
4. Create your first code:

```
/cdk add HelloWorld give %player% diamond 3 5
```

5 uses, 3 diamonds each. Players redeem with `/cdk use HelloWorld`, or just by typing
`HelloWorld` in chat.

---

## Requirements

| | |
|---|---|
| Minecraft | **1.21 – 1.21.11** (tested on every Paper build in the 1.21.x line) |
| Server | Paper, Spigot, Purpur, Leaf |
| Java | **21 or newer** (the jar is Java 21 bytecode) |
| Dependencies | None |

Folia is **not** supported (`folia-supported: false`).

---

## Commands

All commands start with `/cdk` (alias: `/vcdk`).

| Command | Description | Permission |
|---|---|---|
| `/cdk help` | Show help | `velocdk.use` |
| `/cdk list` | List every code and its status | `velocdk.use` |
| `/cdk info <code>` | Details, command list and usage log | `velocdk.use` |
| `/cdk use <code>` | Redeem a code yourself | `velocdk.use` |
| `/cdk add <code> <commands> <uses>` | Create a code | `velocdk.admin` |
| `/cdk set count <code> <number\|inf>` | Change the redemption limit | `velocdk.admin` |
| `/cdk set time <code> <number> <min\|hour\|day>` | Set the expiry | `velocdk.admin` |
| `/cdk remove <code>` | Delete a code | `velocdk.admin` |

`velocdk.use` is granted to everyone by default; `velocdk.admin` defaults to operators.

---

## Examples

```bash
# 5 uses, gives 3 diamonds each time
/cdk add HelloWorld give %player% diamond 3 5

# Several commands, separated by ';' — no quotes needed
/cdk add VIP give %player% diamond 1;say Welcome %player% 10

# Unlimited uses
/cdk add Unlimited give %player% emerald 64 inf

# Expires in five minutes / two hours / one day
/cdk set time HelloWorld 5 min
/cdk set time HelloWorld 2 hour
/cdk set time HelloWorld 1 day

# Change the use count
/cdk set count HelloWorld 20
```

**Code names** may contain letters, digits and hyphens only: `[A-Za-z0-9-]+`.
Lookups are case-insensitive, but the original spelling is kept for display.

---

## Redeem rules

A redemption succeeds only when **all** of these hold:

- the code exists
- it has not expired
- **this player has not redeemed it before** (checked by UUID)
- the remaining use count is not zero (unless `inf`)
- the code has at least one executable command

A failed redemption **never** consumes a use and **never** grants items.

> `inf` means the *global* count is unlimited — the one-redemption-per-player limit still applies.

---

## Data

Everything lives in `plugins/VeloCDK/codes.yml`:

```yaml
codes:
  HelloWorld:
    commands:
      - give %player% diamond 3
    max-uses: 5          # -1 means unlimited
    used: 1              # successful redemptions
    expires-at: 1762500000000   # 0 means never expires
usage:
  HelloWorld:
    - player: Steve
      uuid: 069a79f4-44e9-4726-a5be-fca90e38aaf5
      at: 1762480000000
```

---

## Language

Player-facing messages are currently **Simplified Chinese**.

---

## Documentation

- [Usage (中文)](docs/usage-zh.md)
- [Usage (English)](docs/usage-en.md)
- [Compatibility matrix](docs/compatibility.md)
- [Changelog](CHANGELOG.md)

---

## Verification

This build was tested on **11 servers** (every Paper build in the 1.21.x line plus Leaf 1.21.11)
with **307 assertions, 0 failures**, driven by automated clients that actually joined the game,
redeemed codes and received items. See [docs/compatibility.md](docs/compatibility.md).

---

## License

No license has been declared. All rights reserved by the author unless stated otherwise.

VeloCDK is part of the **SHINE Network** toolset.
