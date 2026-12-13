# Compatibility

## Requirements

| | |
|---|---|
| Minecraft | **1.21 – 1.21.11** |
| Server | Paper, Spigot, Purpur, Leaf |
| Java | **21 or newer** |
| Dependencies | None |

The jar is compiled to **Java 21 bytecode** (class file major version 65). Servers running
Java 17 or older cannot load it.

---

## Test matrix

Every Paper build in the 1.21.x line was tested individually, plus the Leaf 1.21.11 server used
for the deep test.

| Minecraft | Paper build | Plugin loads | Functional tests | Result |
|---|---|---|---|---|
| 1.21 | 130 | yes | 20/20 | pass |
| 1.21.1 | 133 | yes | 20/20 | pass |
| 1.21.3 | 83 | yes | 20/20 | pass |
| 1.21.4 | 232 | yes | 20/20 | pass |
| 1.21.5 | 114 | yes | 20/20 | pass |
| 1.21.6 | 48 | yes | 20/20 | pass |
| 1.21.7 | 32 | yes | 20/20 | pass |
| 1.21.8 | 60 | yes | 20/20 | pass |
| 1.21.9 | 59 | yes | 20/20 | pass |
| 1.21.10 | 130 | yes | 20/20 | pass |
| 1.21.11 | Leaf 1.21.11 | yes | 20/20 + 87 deep checks | pass |

**Total: 307 assertions, 0 failures.**

> Minecraft 1.21.2 is absent because Paper never published a build for it.

---

## How it was tested

Real servers, real clients — not unit tests or a simulator.

For each version the harness:

1. started the actual Paper server with the plugin installed
2. connected automated clients (mineflayer) that joined the world as players
3. ran `/cdk help`, created a code, redeemed it, and **checked the items actually arrived in
   the player's inventory**
4. redeemed a second time to confirm the one-per-player rule
5. redeemed a different code **by typing it in chat**, confirming the message was intercepted
   and the reward delivered
6. checked other players never saw the raw code
7. confirmed ordinary chat still broadcast normally
8. inspected `/cdk info` (all three blocks), `/cdk list`, `set count`, `set time`
9. confirmed a non-operator was refused administrative commands

The 87 additional checks on 1.21.11 covered concurrency (6 players racing a 3-use code),
persistence across a full server restart, permission isolation, and edge cases.

---

## Why it works across versions

The plugin contains **no NMS or CraftBukkit internals** — no `net.minecraft.*`, no
`org.bukkit.craftbukkit.*`. Everything goes through the public Bukkit/Paper API, so behaviour does
not depend on server implementation details.

The chat-redemption listener uses `AsyncPlayerChatEvent`, which Paper deprecated after 1.19.1 in
favour of `AsyncChatEvent`. It still functions on every tested version and produces **no
deprecation warnings** in any server log.

---

## Server software

| Software | Status | Notes |
|---|---|---|
| **Paper** | Tested | All 1.21.x builds verified |
| **Leaf** | Tested | Used for the 1.21.11 deep test |
| **Purpur** | Expected to work | Paper fork; inherits compatibility |
| **Spigot** | Expected to work | Standard Bukkit API only |
| **Folia** | **Not supported** | `folia-supported: false`; commands dispatch on the main thread |

---

## Not tested

- **Minecraft 1.22+** — unknown; would need a rebuild and retest.
- **Minecraft 1.20.x and older** — out of scope (`api-version: 1.21`).
- **Spigot / Purpur standalone** — not started individually, but they share the Bukkit API
  surface this plugin uses.

---

## Java note

All tests ran on OpenJDK 25. The bytecode target is Java 21, so any Java 21+ runtime should work.
