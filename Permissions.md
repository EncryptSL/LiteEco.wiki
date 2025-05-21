
<div align=center>

<img src="https://i.ibb.co/gvpv3CX/LiteEco.jpg" width=800>

</div>

---

LiteEco offers a comprehensive set of permissions that grant precise control over player and admin commands, allowing you to regulate access to specific features within your Minecraft server's economy system.

[//]: # (With these fine-grained permissions, you can customize the gameplay experience, ensuring a fair and balanced economic environment for all players.)

You can use the permission groups to give access to all children permissions.

## Player commands

`lite.eco.player`

```YAML
# Main player command for LiteEco.
/money:
  Permission: lite.eco.money

# Shows commands for players.
/money help:
  Permission: lite.eco.help

# Check your account balance or the balance of another player.
/money bal [player] [currency]:
  Permission: lite.eco.balance
  Permission: lite.eco.balance.(currency) # Allow check selected balance of currency - this also is connected with suggestions.
  Permission: lite.eco.balance.others # Allow check others balance.
  Permission: lite.eco.balance.* # Allows check all exists of currencies

# Shows the richest players.
/money top [page] [currency]:
  Permission: lite.eco.top

# Send your money to another player.
/money pay <player> <amount> [currency]:
  Permission: lite.eco.pay
  Permission: lite.eco.pay.(currency) # Allow pay with selected currency
  Permission: lite.eco.pay.* # Allow pay with all currencies.
```

## Admin commands

`lite.eco.admin`
- `lite.eco.suggestion.players`
  - Shows player nicknames to admins.

```YAML
# Main admin command for LiteEco.
/eco:
  Permission: lite.eco.admin.eco

# Shows available commands for admins.
/eco help:
  Permission: lite.eco.admin.help

# Add money to a player.
/eco add <player> <amount> [currency]:
  Permission: lite.eco.admin.add

# Add money to everyone.
/eco gadd <amount>: # Removed in version 1.4.4
/eco global add <amount> [currency]: # New since 1.4.9-SNAPSHOT
  Permission: lite.eco.admin.gadd
  Permission: lite.eco.admin.global.add # New since 1.4.9

# Set a fixed money amount for a player.
/eco set <player> <amount> [currency]:
  Permission: lite.eco.admin.set

# Set a fixed money amount for everyone.
/eco gset <amount>: # Removed in version 1.4.4
/eco global set <amount> [currency]: New since 1.4.9
  Permission: lite.eco.admin.gset
  Permission: lite.eco.admin.global.set # New since 1.4.9

# Withdraw money from a player.
/eco remove <player> <amount>: # Removed in version 1.4.4
/eco withdraw <player> <amount> [currency]: # New since 1.4.9
  Permission: lite.eco.admin.remove
  Permission: lite.eco.admin.withdraw # New since 1.4.4

# Withdraw money from everyone.
/eco gremove <amount>: # Removed in version 1.4.4
/eco global withdraw <amount> [currency]: # New since 1.4.9
  Permission: lite.eco.admin.gremove
  Permission: lite.eco.admin.global.withdraw # New since 1.4.9

# This command remove player account with balance and his cache from database.
/eco delete <account> [currency]
  Permission: lite.eco.admin.delete

# Monolog - Information about payment, withdraw, deposit etc...
# New Since 1.4.5
/eco monolog [page] [player]:
  Permission: lite.eco.admin.monolog

# Purge data that meet certain requirements.
/eco purge <argument> [currency]:
/eco database purge <argument> [currency]: New since 1.5.6
  Permission: lite.eco.admin.purge

# Migrate the database between SQL or CSV.
/eco migration <argument>:
/eco database export <argument>: # New since 1.5.6
  Permission: lite.eco.admin.migration
  Permission: lite.eco.admin.export

# Convert economy from other plugin to LiteEco
# But not to other plugin.
# Since 1.4.2 and above.
/eco convert <economy>:
/eco database import: # New since 1.5.6
  Permission: lite.eco.admin.convert
  Permission: lite.eco.admin.import # New since 1.5.6

# Create non player accounts and save into database.
/eco debug create accounts <amount>:
  Permission: lite.eco.debug.create.accounts

# Switch the translation language.
/eco config lang [LANG_KEY]:
  Permission: lite.eco.admin.lang

# Reload the configuration.
/eco config reload:
  Permission: lite.eco.admin.reload
```