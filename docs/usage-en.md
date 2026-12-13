# VeloCDK — Usage

Complete reference for server administrators.

> Note: in-game messages are currently Chinese. Command syntax documented here is always valid.

---

## Installation

1. Put `VeloCDK-1.0.0.jar` into your server's `plugins/` folder.
2. Restart the server (or run `/reload confirm`).
3. The console prints `Welcome!` — the plugin is ready.

**Requirements**: Paper / Spigot / Purpur / Leaf 1.21 – 1.21.11, **Java 21+**.

`plugins/VeloCDK/codes.yml` is created automatically on first start.

---

## Commands

All commands start with `/cdk` (alias `/vcdk`).

| Command | Description | Permission |
|---|---|---|
| `/cdk help` | Show help | `velocdk.use` |
| `/cdk list` | List every code and its status | `velocdk.use` |
| `/cdk info <code>` | Details: fields, commands, usage log | `velocdk.use` |
| `/cdk use <code>` | Redeem a code yourself | `velocdk.use` |
| `/cdk add <code> <commands> <uses>` | Create a code | `velocdk.admin` |
| `/cdk set count <code> <number\|inf>` | Change the redemption limit | `velocdk.admin` |
| `/cdk set time <code> <number> <min\|hour\|day>` | Set the expiry | `velocdk.admin` |
| `/cdk remove <code>` | Delete a code | `velocdk.admin` |

---

## Creating codes

```
/cdk add <code> <commands...> <uses>
```

- **Commands need no quotes** and may contain spaces.
- Separate several commands with a semicolon (`;`).
- `%player%` is replaced with the redeeming player's name.
- Commands always run **as the console**.
- **Uses** is the last argument: a positive integer, or `inf` for unlimited.

### Examples

```bash
# 5 uses, 3 diamonds each
/cdk add HelloWorld give %player% diamond 3 5

# Two commands, 10 uses
/cdk add VIP give %player% diamond 1;say Welcome %player% 10

# Unlimited
/cdk add Unlimited give %player% emerald 64 inf
```

Quoting is optional — if you write `"give %player% diamond 1;say hi"`, the quotes are stripped
automatically.

### Code naming rules

Letters, digits and hyphens only: `[A-Za-z0-9-]+`

| Code | Valid |
|---|---|
| `HelloWorld` | yes |
| `SPRING-2025` | yes |
| `Hello_World` | no (underscore) |
| Non-ASCII | no |

Lookups are case-insensitive; the original spelling is preserved for display.

---

## Limits and expiry

```bash
/cdk set count HelloWorld 20       # 20 redemptions
/cdk set count HelloWorld inf      # unlimited

/cdk set time HelloWorld 5 min     # expires in 5 minutes
/cdk set time HelloWorld 2 hour    # expires in 2 hours
/cdk set time HelloWorld 1 day     # expires in 1 day
```

Re-running `set time` restarts the countdown from now.

---

## Viewing

### `/cdk list`

```
──────── 兑换码列表 (共2个) ────────
● HelloWorld 剩余 5 次 · 1小时59分钟59秒 后过期
● Infinite   剩余 ∞ 次 · 永不过期
────────
```

Dot colour: green = redeemable, red = expired or exhausted.

### `/cdk info <code>`

Three blocks — details, command list, usage log:

```
──────── 详细信息 ────────
兑换码  HelloWorld
状态    可兑换
剩余    4 / 5 次
过期    1小时59分钟59秒后
──────── 命令列表 ────────
 1. give %player% diamond 3
 2. say 欢迎 %player%
──────── 使用记录 ────────
总计 1 人 · 剩余 4 次
 1. Steve (2025-11-07 21:46:40)
────────
```

---

## How players redeem

Both require `velocdk.use` (granted to everyone by default).

**1. The command**

```
/cdk use HelloWorld
```

**2. Type the code in chat**

A player sends `HelloWorld`. The plugin cancels that message (so other players never see the
code) and runs the reward on the main thread.

> Only messages **exactly equal** to a registered code are intercepted. Ordinary chat, and
> messages merely containing a code mid-sentence, pass through untouched.

---

## Redeem rules

All of the following must hold:

1. The code exists
2. It has not expired
3. **This player has not redeemed it before** (by UUID)
4. Remaining uses is not zero (unless `inf`)
5. At least one executable command is attached

Failures are reported per case (unknown / expired / already redeemed / exhausted / misconfigured).

**A failed redemption never consumes a use and never grants items.**

> `inf` means the *global* count is unlimited — the one-per-player limit still applies.

---

## Permissions

| Node | Default | Description |
|---|---|---|
| `velocdk.use` | everyone | View and redeem |
| `velocdk.admin` | operators | Create, edit, delete |

There is deliberately no permission on `/cdk` itself, so `list`, `info` and `help` stay available
to all players; administrative sub-commands are checked individually.

---

## Data file

`plugins/VeloCDK/codes.yml`

```yaml
codes:
  HelloWorld:
    commands:
      - give %player% diamond 3
    max-uses: 5          # -1 = unlimited
    used: 1
    expires-at: 1762500000000   # 0 = never
usage:
  HelloWorld:
    - player: Steve
      uuid: 069a79f4-44e9-4726-a5be-fca90e38aaf5
      at: 1762480000000
```

Saves are atomic (temp file + move). A corrupted file logs a warning instead of crashing or
wiping your codes.

---

## FAQ

**Can other players see a code someone redeems in chat?**
No — the message is cancelled before it is broadcast.

**Does the one-per-player limit survive a name change?**
Yes. It is keyed on UUID.

**Can concurrent redemptions over-issue?**
No. Verified: 6 players hitting a 3-use code produced exactly 3 successes.

**Does one failing reward command stop the rest?**
No. The failure is logged and the remaining commands still run.

**Is Folia supported?**
No. Commands are dispatched on the main thread.

**Is 1.20 supported?**
No. The plugin targets `api-version: 1.21` and is tested on 1.21 – 1.21.11.
