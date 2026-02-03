# Configuration Guide

The CodecBuilder provides a type-safe, fluent API for creating configurations with automatic serialization/deserialization.

## Overview

The CodecBuilder enables:

- **Type-Safe Configuration** - Fluent DSL with method references
- **Automatic Serialization** - JSON/YAML serialization
- **Default Values** - Optional default values for fields
- **Compile-Time Safety** - Type-checking at compile time

## Creating a Configuration

### 1. Define Config Class

```java
import lombok.Getter;
import lombok.Setter;

@Getter
@Setter
public class DbConfig {
    
    private String hostname;
    private Integer port;
    private String username;
    private String database;
    private String password;
}
```

### 2. Create Codec

```java
import com.hypixel.hytale.codec.Codec;
import com.hypixel.hytale.codec.builder.BuilderCodec;
import dev.spacetivity.tobi.hylib.hytale.api.HytaleProvider;

public class DbConfig {
    
    private String hostname;
    private Integer port;
    private String username;
    private String database;
    private String password;
    
    public static BuilderCodec<DbConfig> CODEC = HytaleProvider.getApi()
        .newCodec(DbConfig.class)
        .field("Hostname", Codec.STRING, DbConfig::setHostname, DbConfig::getHostname)
        .withDefault("localhost")
        .and()
        .field("Port", Codec.INTEGER, DbConfig::setPort, DbConfig::getPort)
        .withDefault(5520)
        .and()
        .field("Username", Codec.STRING, DbConfig::setUsername, DbConfig::getUsername)
        .withDefault("root")
        .and()
        .field("Database", Codec.STRING, DbConfig::setDatabase, DbConfig::setDatabase)
        .withDefault("game_db")
        .and()
        .field("Password", Codec.STRING, DbConfig::setPassword, DbConfig::getPassword)
        .withDefault("password")
        .and()
        .build();
}
```

## Using Configuration

### In Hytale Plugin

```java
import com.hypixel.hytale.server.core.plugin.JavaPlugin;
import com.hypixel.hytale.server.core.util.Config;

public class MyPlugin extends JavaPlugin {
    
    private Config<DbConfig> dbConfig;
    
    public MyPlugin(JavaPluginInit init) {
        super(init);
        this.dbConfig = withConfig("DbConfig", DbConfig.CODEC);
    }
    
    @Override
    protected void setup() {
        super.setup();
        
        // Save config (creates file with default values if not present)
        this.dbConfig.save();
        
        // Read config
        DbConfig config = dbConfig.get();
        String hostname = config.getHostname();
        int port = config.getPort();
    }
}
```

## Field Types

### String

```java
.field("Name", Codec.STRING, Config::setName, Config::getName)
```

### Integer

```java
.field("Port", Codec.INTEGER, Config::setPort, Config::getPort)
```

### Boolean

```java
.field("Enabled", Codec.BOOLEAN, Config::setEnabled, Config::getEnabled)
```

### Double

```java
.field("Price", Codec.DOUBLE, Config::setPrice, Config::getPrice)
```

### List

```java
.field("Items", Codec.listOf(Codec.STRING), Config::setItems, Config::getItems)
```

### Map

```java
.field("Settings", Codec.mapOf(Codec.STRING, Codec.INTEGER), Config::setSettings, Config::getSettings)
```

### Nested Config

```java
.field("Database", DatabaseConfig.CODEC, Config::setDatabase, Config::getDatabase)
```

## Default Values

### With Default Value

```java
.field("Hostname", Codec.STRING, Config::setHostname, Config::getHostname)
.withDefault("localhost")
.and()
```

### Without Default Value

```java
.field("Hostname", Codec.STRING, Config::setHostname, Config::getHostname)
.and()
```

**Note:** Fields without default values must be present in the config file, otherwise an error will be thrown.

## Complex Example

```java
import lombok.Getter;
import lombok.Setter;
import com.hypixel.hytale.codec.Codec;
import com.hypixel.hytale.codec.builder.BuilderCodec;
import dev.spacetivity.tobi.hylib.hytale.api.HytaleProvider;
import java.util.List;
import java.util.Map;

@Getter
@Setter
public class PluginConfig {
    
    private boolean enabled;
    private String language;
    private DatabaseConfig database;
    private List<String> features;
    private Map<String, Integer> limits;
    
    public static BuilderCodec<PluginConfig> CODEC = HytaleProvider.getApi()
        .newCodec(PluginConfig.class)
        .field("Enabled", Codec.BOOLEAN, PluginConfig::setEnabled, PluginConfig::isEnabled)
        .withDefault(true)
        .and()
        .field("Language", Codec.STRING, PluginConfig::setLanguage, PluginConfig::getLanguage)
        .withDefault("en")
        .and()
        .field("Database", DatabaseConfig.CODEC, PluginConfig::setDatabase, PluginConfig::getDatabase)
        .and()
        .field("Features", Codec.listOf(Codec.STRING), PluginConfig::setFeatures, PluginConfig::getFeatures)
        .withDefault(List.of("feature1", "feature2"))
        .and()
        .field("Limits", Codec.mapOf(Codec.STRING, Codec.INTEGER), PluginConfig::setLimits, PluginConfig::getLimits)
        .withDefault(Map.of("maxPlayers", 100))
        .and()
        .build();
}

@Getter
@Setter
class DatabaseConfig {
    
    private String hostname;
    private Integer port;
    
    public static BuilderCodec<DatabaseConfig> CODEC = HytaleProvider.getApi()
        .newCodec(DatabaseConfig.class)
        .field("Hostname", Codec.STRING, DatabaseConfig::setHostname, DatabaseConfig::getHostname)
        .withDefault("localhost")
        .and()
        .field("Port", Codec.INTEGER, DatabaseConfig::setPort, DatabaseConfig::getPort)
        .withDefault(3306)
        .and()
        .build();
}
```

## Best Practices

1. **Use Lombok** - `@Getter` and `@Setter` for clean code
2. **Set Default Values** - For all optional fields
3. **Method References** - Use method references instead of lambdas
4. **Nested Configs** - For complex structures
5. **CODEC as static final** - For better performance

## Next Steps

- **[Localization Guide](Localization-Guide)** - Implement multi-language support
- **[Database Guide](Database-Guide)** - Set up database connections
