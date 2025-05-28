<div align=center>
<img src="https://i.ibb.co/gvpv3CX/LiteEco.jpg" width=800>
</div>

***
LiteEco gives you control over every command it contains.

A nice experience can also be that with one permission you can grant a group access to all the commands that are intended for it, an example could be players or admins.
***
Commands
---

## Player commands
Permission grant all access to player commands and subcommands
`lite.eco.player`

### `/money`
* Description: Main player command for LiteEco.
* Usage: /money
* Permission: lite.eco.money
### `/money help`
* Description:  Shows commands for players.
* Usage: /money help
* Permission: lite.eco.help
### `/money bal`
* Description: Check your account balance or the balance of another player.
* Usage /money bal [player] [currency]
* Permission command: lite.eco.balance
   * Permission: lite.eco.balance.your_currency
      * Description: Permission allow check selected balance of currency and suggestion of currency
   * Permission: lite.eco.balance.others
      * Description: Allow check others balance.
   * Permission: lite.eco.balance.*
      * Description: Allows check check all currencies and suggestions.
 ### `/money top`
 * Description: Shows the richest players.
 * Usage: /money top [page] [currency]
 * Permission: lite.eco.top
 ### `/money pay`
 * Description: Send your money to another player.
 * Permission: lite.eco.pay
   * Permission: lite.eco.pay.your_currency
     * Description: Allow pay with selected currency
   * Permission: lite.eco.pay.*
     * Description: Allow pay with all currencies

## Admin commands
Permission grant access to all admin commands and subcommands of LiteEco.
`lite.eco.admin`
- `lite.eco.suggestion.players`
  - Shows player nicknames to admins.

### `/eco`
* Description: Main admin command for LiteEco.
* Usage: /eco
* Permission: lite.eco.admin.eco
### `/eco help`
* Description: Shows available commands for admins.
* Usage: /eco help
* Permission: lite.eco.admin.help
### `/eco add`
* Description: Add money to player.
* Note:  You can use minecraft vanilla selectors main feature is if you want add to all and players are offline you can use @a selector others not works if server is empty ! 
* Usage: /eco add <player> <amount> [currency]
  * Example: /eco add Notch  15 dollars
  * Example: /eco add @a 15 dollars
  * Example: /eco add @r ....
* Permission: lite.eco.admin.add
### `/eco set`
* Description: Set a fixed money amount for a player.
* Note:  You can use minecraft vanilla selectors main feature is if you want set money to players and server is empty use @a selector others not work if server is empty ! 
* Usage: /eco set <player> <amount> [currency]
  * Example: /eco set Notch  15 dollars
  * Example: /eco set @a 15 dollars
  * Example: /eco set @r ....
* Permission: lite.eco.admin.set
### `/eco withdraw`
* Description: Withdraw money from a player.
* Note:  You can use minecraft vanilla selectors main feature is if you want withdraw from all and players are offline you can use @a selector others not work if server is empty ! 
* Usage: /eco withdraw <player> <amount> [currency]
  * Example: /eco withraw Notch  15 dollars
  * Example: /eco withdraw @a 15 dollars
  * Example: /eco withdraw @r ....
* Permission: lite.eco.admin.withdraw
### `/eco delete`
* Description: This command remove player account with balance and his cache from database.
* Usage: /eco delete <account> [currency]
  * Example: /eco delete Notch dollars
* Permission: lite.eco.admin.delete
### `/eco monolog`
* Description: Monolog - Information about payment, withdraw, deposit etc...
* Usage: /eco monolog [page] [player]
   * Example: /eco monolog 1 Notch
* Permission: lite.eco.admin.monolog
### `/eco database purge`
* Description: Purge data that meet certain requirements.
* Usage: /eco database purge <argument> [currency]
  * Arguments: ACCOUNTS, NULL_ACCOUNTS, DEFAULT_ACCOUNTS, MONOLOG
    *  ACCOUNTS: Remove all accounts from selected currency table
    * NULL_ACCOUNTS: Remove all null accounts without name
    * DEFAULT_ACCOUNTS: Remove all accounts with default money value
    * MONOLOG: Remove all monolog data.
  * Example: /eco database purge ACCOUNTS dollars
  * Example: /eco database purge .... and others options
* Permission: lite.eco.admin.purge
### `/eco database export`
* Description: Export the table from database between SQL or CSV or Legacy table.
* Usage: /eco database export <argument>
  * Arguments: SQL, CSV, LEGACY_TABLE, SQL_LITE_FILE
    * SQL - Export selected currency table to sql file.
    * CSV - Export selected currency table to csv file.
    * LEGACY_TABLE - Export selected currency table from old existed table to new table of LiteEco
      * Please don't use this option if you don't have old plugin up 1.4.0.
    * SQL_LITE_FILE  - Export from database.db selected currency table to sql file.
* Permission: lite.eco.admin.export
### `/eco database import`
* Description: Import economy from other plugins to LiteEco table of selected currency
* Usage: /eco database import <argument> [currency]
   * Arguments: EssentialsX, BetterEconomy, ScruffyBoyEconomy, CraftConomy3
     * EssentialsX - Import balance from plugin EssentialsX to selected currency table into LiteEco
     * BetterEconomy - Import balance from plugin BetterEconomy to selected currency table into LiteEco
     * ScruffyBoyEconomy - Import balance from plugin Economy to selected currency table into LiteEco
     * CraftConomy3 - Import balance from plugin CraftConomy2 to selected currency table into LiteEco
 * Example: /eco database import EssentialsX dollars
 * Example: /eco database import BetterEconomy
* Permission: lite.eco.admin.import
### `/eco config lang`
* Description: Switch the translation language.
* Usage: /eco config lang <lang_key>
  * LangKeys: CS_CZ, EN_US, ES_ES, JA_JP, DE_DE, PL_PL, PT_BR, TR_TR, ZH_CN 
  * Example: /eco config lang CS_CZ 
* Permission: lite.eco.admin.lang
### `/eco config reload`
* Description: Reload the plugin configuration.
* Usage: /eco config reload
* Permission: lite.eco.admin.reload