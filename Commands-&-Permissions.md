# 🛠 Commands & Permissions

SuiteX provides a robust set of commands for server control and gameplay management. Below is a full overview of commands and the permissions required to use them.

---

## 📜 Command Reference

| **Label** | **Usage** | **Permission** |
|----------|-----------|----------------|
| `suitex` | `/suitex` | `suitex.admin` |
| `setspawn` | `/setspawn` | `suitex.command.setspawn` |
| `spawn` | `/spawn` | `suitex.command.spawn` |
| `speed` | `/speed` | `suitex.command.speed` |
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
| `suitex.creativemanager.bypass` | bypasses automatic creative changer prevention |
| `suitex.exempt.mute` | bypasses chat when muted |

---

## 🧪 Notes
- Permissions can be assigned via a permissions manager like LuckPerms.
- Players without the appropriate permission will receive a default "no permission" message. (Editable in messages.yml)
