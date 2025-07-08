# 🛠 Commands & Permissions

SuiteX provides a robust set of commands for server control and gameplay management. Below is a full overview of commands and the permissions required to use them.

---

## 📜 Command Reference

| **Label** | **Usage** | **Permission** |
|----------|-----------|----------------|
| `suitex` | `/suitex` | `suitex.admin` |
| `setspawn` | `/setspawn` | `suitex.command.setspawn` |
| `spawn` | `/spawn` | `suitex.command.spawn` |
| `gamemode` | `/gamemode <mode> [player]` | `suitex.command.gamemode` |
| `gm0` | `/gm0` | `suitex.command.gamemode.0` |
| `gm1` | `/gm1` | `suitex.command.gamemode.1` |
| `gm2` | `/gm2` | `suitex.command.gamemode.2` |
| `gm3` | `/gm3` | `suitex.command.gamemode.3` |
| `gms` | `/gms` | `suitex.command.gamemode.0` |
| `gmc` | `/gmc` | `suitex.command.gamemode.1` |
| `gma` | `/gma` | `suitex.command.gamemode.2` |
| `gmsp` | `/gmsp` | `suitex.command.gamemode.3` |
| `midnight` | `/midnight` | `suitex.command.midnight` |
| `night` | `/night` | `suitex.command.night` |
| `day` | `/day` | `suitex.command.day` |
| `rain` | `/rain` | `suitex.command.rain` |
| `noon` | `/noon` | `suitex.command.noon` |

> `<>` = required argument | `[]` = optional argument

---

## 🔐 Permission Nodes (Main Functional Access)

| **Node** | **Description** |
|----------|-----------------|
| `suitex.admin` | Grants access to SuiteX base commands and admin-level features |
| `suitex.command.setspawn` | Allows the player to set the server spawn point |
| `suitex.command.spawn` | Allows teleportation to the server spawn |
| `suitex.command.gamemode` | Grants access to `/gamemode` command and aliases |
| `suitex.command.gamemode.0` | Allows switching to Survival mode |
| `suitex.command.gamemode.1` | Allows switching to Creative mode |
| `suitex.command.gamemode.2` | Allows switching to Adventure mode |
| `suitex.command.gamemode.3` | Allows switching to Spectator mode |
| `suitex.command.midnight` | Sets time to midnight |
| `suitex.command.night` | Sets time to night |
| `suitex.command.day` | Sets time to day |
| `suitex.command.noon` | Sets time to noon |
| `suitex.command.rain` | Triggers rainy weather |

---

## 🧪 Notes
- Permissions can be assigned via a permissions manager like [LuckPerms](w).
- Players without the appropriate permission will receive a default "no permission" message. (Editable in messages.yml)
