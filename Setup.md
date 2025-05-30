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
#Official settings for this plugin.
plugin:
  # Translations list of supported locales below
  # https://github.com/EncryptSL/LiteEco/blob/main/src/main/kotlin/encryptsl/cekuj/net/api/enums/LangKey.kt
  translation: EN_US
  # Plugin prefix
  prefix: "<dark_gray>[<green>Eco<dark_gray>] <dark_green>»</dark_gray>"
  # Enable or disable Metrics
  metrics: true
  # Enable or disable Vault Debug
  vault-debug: false
  # Settings for modifiable players suggestion.
  # Enabled: Offline Players Suggestion..
  # Disabled: Online Players Suggestion...
  offline-suggestion-players: true
```

## Economy Settings - MultiCurrencies

This section allows you to customize various aspects of the in-game currency system used by LiteEco.

These settings help you define the appearance and behavior of the virtual currency within your server.

```YAML
economy:
  currencies: # Since 1.4.8 to new versions
    # Don't change this currency because this is implemented for vault....
    # Key of currencies is name of table please don't change this value if you don't want to lose data.
    dollars:
      currency_name: dollars
      currency_plural_name: dollars
      currency_singular_name: dollar
      # Currency Format
      currency_format: '$ <money>'
      # This amount is granted to players who don't have an existing account in the database.
      starting_balance: 30
      # This amount is checked when player is above allowed limit
      balance_limit: 1000000
      # Enabled or disable balance limit, disabled check mean fully for paid amounts by player, given/set by admins.
      balance_limit_check: true
      # Convert large currency values into a more compact format.
      compact_display: false

    # Example of other currencies
    # Don't change this currency because this is implemented for vault....
    # Key of currencies is name of table please don't change this value if you don't want to lose data.
    # credits:
        # currency_name: credits
        # currency_plural_name: credits
        # currency_singular_name: credit
        # Currency Format
        # currency_format: '€ <money>'
        # # This amount is granted to players who don't have an existing account in the database.
        # starting_balance: 30
        # # This amount is checked when player is above allowed limit
        # balance_limit: 1000000
        # # Enabled or disable balance limit, disabled check mean fully for paid amounts by player, given/set by admins.
        # balance_limit_check: true
        # # Convert large currency values into a more compact format.
        # compact_display: false

  # Enable logging about economies activities add, set, withdraw, pay money.
  # Command /eco monolog [player]
  monolog_activity: true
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

# 📦 Database Settings

LiteEco supports multiple database types for storing plugin data, including **SQLite**, **MySQL**, **MariaDB**, and **PostgreSQL**.

You can configure the database connection in the `config.yml` file under the `database:` section.

---

## ⚙️ Configuration Example

```yaml
database:
  connection:
    driverClassName: "org.sqlite.JDBC"
    jdbc_url: "jdbc:sqlite:plugins/LiteEco/database.db"
    username: user_name
    password: password

  sql-plugin-logger: false
```

---

## 🗃️ Supported Database Types

You can use any of the following database systems by setting the appropriate `driverClassName` and `jdbc_url`:

### • SQLite
- **JDBC URL**:  
  ```
  jdbc:sqlite:plugins/LiteEco/database.db
  ```
- **Driver**:  
  ```
  org.sqlite.JDBC
  ```

### • MySQL
- **JDBC URL**:  
  ```
  jdbc:mysql://your_host:port/name_of_database
  ```
- **Driver**:  
  ```
  com.mysql.cj.jdbc.Driver
  ```
- ⚠️ **Note**: Do **not** use this driver with MariaDB version 11.x or newer.

### • MariaDB
- **JDBC URL**:  
  ```
  jdbc:mariadb://your_host:port/name_of_database
  ```
- **Driver**:  
  ```
  org.mariadb.jdbc.Driver
  ```
- 🔗 [Driver issue reference (JetBrains)](https://youtrack.jetbrains.com/issue/EXPOSED-170)

### • PostgreSQL
- **JDBC URL**:  
  ```
  jdbc:postgresql://your_host:port/name_of_database
  ```
- **Driver**:  
  ```
  org.postgresql.Driver
  ```

---

## 🔐 Authentication

For **MySQL** and **MariaDB**, you must provide:

- `username`: The database user
- `password`: The user's password

These are not required for **SQLite**.

---

## 🛠️ Troubleshooting

- If you experience issues with SQL queries or connections, you can enable the plugin's internal SQL logger:

```yaml
sql-plugin-logger: true
```

This may help with debugging database-related problems.

---

## ✅ Tips

- Always verify your `driverClassName` matches the database type you're using.
- Ensure your database server allows external connections if you're hosting it remotely.
- When using SQLite, no external server is required – the database is stored locally.