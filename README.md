# SimpleShop

A clean GUI shop for Paper servers that you can **edit without touching a config file**.

Players type `/shop`, pick a category, and buy or sell with a click. Admins type `/shop edit` and change everything from the same kind of menu.

| Shop | In-game editor | Sell menu |
|:---:|:---:|:---:|
| ![The main menu with five categories](docs/images/main-menu.png) | ![The editor, with green spots for new categories](docs/images/editor.png) | ![The sell menu with items in it](docs/images/sell-menu.png) |

## Features

**For players**
- Category menus with pages: left click to buy, right click to sell, hold shift for a full stack
- `/sell` opens a menu where you drop in items and get paid when you close it
- `/sell hand` and `/sell all` for quick selling, each with its own permission so they can be a VIP perk

**For admins**
- **In-game editor:** add items from your inventory, set prices in chat, and move things around by clicking
- **Any item:** potions, enchanted books, and named or filled items work, not just plain blocks
- **Command items:** sell ranks, crate keys or kits
- **Rank prices:** give VIPs a discount when buying and a bonus when selling
- **Transaction log:** see who bought and sold what, and when (optional)
- **Fully configurable:** every message, sound, icon and button position, with `&a` codes, `&#ff8800` hex colors and MiniMessage

**Built to be safe**
- Items can't be taken out of the menus by clicking, dragging, shift-clicking or number keys
- Money and items always change together, or not at all
- Items in the sell menu are sold or given back, even if the player dies, disconnects or the server stops
- Renamed or enchanted items are never sold as plain ones
- Warns you when an item sells for more than it costs, including with rank prices
- If a file has a mistake, the shop keeps running with the old settings

## Requirements

- Paper 1.21.11 or newer
- [Vault](https://www.spigotmc.org/resources/vault.34315/)
- An economy plugin that supports Vault, such as [EssentialsX](https://essentialsx.net/)

## Installation

1. Download [`SimpleShop-1.1.1.jar`](SimpleShop-1.1.1.jar?raw=true) and put it in the `plugins` folder, together with Vault and your economy plugin.
2. Restart the server.
3. Type `/shop edit` in game to set up your shop.

## Commands

| Command | What it does | Permission |
|---|---|---|
| `/shop` | Opens the shop | `simpleshop.use` |
| `/shop <category>` | Opens one category directly | `simpleshop.use` |
| `/sell` | Opens the sell menu | `simpleshop.sell.menu` |
| `/sell hand` | Sells the stack in your hand | `simpleshop.sell.hand` |
| `/sell all` | Sells everything the shop buys | `simpleshop.sell.all` |
| `/shop edit` | Opens the editor | `simpleshop.admin` |
| `/shop reload` | Reloads all files | `simpleshop.admin` |

## Permissions

| Permission | What it allows | Default |
|---|---|---|
| `simpleshop.use` | Open the shop and buy | Everyone |
| `simpleshop.sell` | Sell by right clicking in the shop | Everyone |
| `simpleshop.sell.menu` | Use the `/sell` menu | Everyone |
| `simpleshop.sell.hand` | Use `/sell hand` | Operators |
| `simpleshop.sell.all` | Use `/sell all` | Operators |
| `simpleshop.admin` | Edit the shop and reload | Operators |
| `simpleshop.admin.commands` | Add console commands to items in the editor | Operators |
| `simpleshop.rank.<name>` | Prices of that rank from `config.yml` | Nobody |

`/sell hand` and `/sell all` are off for normal players, so you can offer them as a perk for a rank.

Commands on items run as the console, so only give `simpleshop.admin.commands` to people you trust with it.

## Configuration

| File | What's in it |
|---|---|
| `config.yml` | Ranks, transaction log, click amounts, menu layout, icons and sounds |
| `prices.yml` | Categories, items and prices. The editor saves here |
| `messages.yml` | Every text |
| `logs/` | One transaction log per day |

### Rank prices

```yaml
ranks:
  vip:                  # permission: simpleshop.rank.vip
    buy-discount: 5     # percent
    sell-bonus: 10
```

### Items by hand

Everything here can also be done with `/shop edit`.

```yaml
categories:
  perks:
    name: "&#ff6f91Perks"
    icon: NETHER_STAR
    slot: 16
    rows: 3
    items:
      - material: DIAMOND
        buy: 400
        sell: 100
      - item: "potion[potion_contents={potion:'minecraft:strong_healing'}]"
        buy: 150
      - material: TRIPWIRE_HOOK
        name: "&6Crate key"
        buy: 500
        commands:
          - "crate give <player> vote <amount>"
```

### Transaction log

```
2026-12-14 10:57:06 | Steve | BUY | 64x COBBLESTONE | $128.00 | balance $872.00
2026-12-14 10:57:31 | Alex | SELL | 12x DIAMOND | $1,200.00 | balance $1,450.00
```

## License

Free to use on any server, including ones that make money. Please don't resell it or upload it somewhere else. See [LICENSE](LICENSE).
