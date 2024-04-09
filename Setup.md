<div align=center>

<img src="https://i.ibb.co/gvpv3CX/LiteEco.jpg" width=800>

</div>

---

Welcome to the LiteEco setup! The configuration file (`config.yml`) is your gateway to customizing the LiteEco plugin according to your server's unique requirements. 

Please ensure to modify these settings as per your server requirements to ensure smooth operation of the LiteEco plugin.

## Plugin Settings

This section contains essential configurations for the LiteEco plugin.

These settings you to define specific settings that govern the overall behavior and features.

```YAML
# Official settings for this plugin.
plugin:
  # Translations list of supported locales below
  # https://github.com/EncryptSL/LiteEco/blob/main/src/main/kotlin/encryptsl/cekuj/net/api/enums/LangKey.kt
  translation: EN_US
  # Plugin prefix
  prefix: "<#64646F>[<#F9AD47>LiteEco<#64646F>]</#64646F>"
  # Enable or disable Metrics
  metrics: true # Since 1.4.5
```

## Economy Settings

This section allows you to customize various aspects of the in-game currency system used by LiteEco.

These settings help you define the appearance and behavior of the virtual currency within your server.

```YAML
economy:
  # Currency Full Format
  # This format replacing currency_name and currency_prefix.
  # Placeholders: <balance>, %balance%, {balance}
  currency_format: "$ <balance> LE"
  # This amount is granted to players who don't have an existing account in the database.
  starting_balance: 30
  # This amount is checked when player is above allowed limit
  balance_limit: 1000000
  # Enabled or disable balance limit, disabled check mean fully for paid amounts by player, given/set by admins.
  balance_limit_check: true
  # Convert large currency values into a more compact format.
  compact_display: false
  # Enable logging about economies activities add, set, withdraw, pay money.
  # Command /eco monolog [player]
  monolog_activity: true # Since 1.4.5
```

## Message Settings

These settings control whether certain messages will be displayed or broadcasted to players.

You can enable or disable each message type using these options:

```YAML
# These settings toggle messages.
messages:
  global:
    notify_add: true
    notify_withdraw: true
    notify_set: true
  target:
    notify_add: true
    notify_withdraw: true
    notify_set: true
```

## Database Settings

These settings are used to configure the database or SQLite connection for storing LiteEco data.

You can choose to use either MySQL or SQLite by providing the appropriate connection details.

```YAML
# Settings for Database or SQLite connection.
database:
  # For SQLite, the path to the SQLite database file: jdbc:sqlite:plugins/LiteEco/database.db
  # For MySQL, the JDBC connection URL in the format: jdbc:mysql://your_host:port/name_of_database
  connection:
    # Settings for JDBC_HOST
    jdbc_url: "jdbc:sqlite:plugins/LiteEco/database.db"
    # The username of the user to connect to your database (MySQL only).
    username: user_name
    # The password of the user to connect to your database (MySQL only).
    password: password
  # You can enable sql-plugin-logger for some problems with database...
  sql-plugin-logger: false # Since version 1.4.4
```