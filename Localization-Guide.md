# Localization Guide

The Localization System provides multi-language support with automatic fallback logic and placeholder support.

**Note:** HyLib uses [HyMessage](https://github.com/tobiasheimboeck/HyMessage) internally for parsing formatted messages in translations. All formatting tags supported by HyMessage can be used in your language files.

## Overview

The Localization System supports:

- **Multiple Languages** - Any number of languages
- **Placeholders** - Dynamic values in translations
- **Fallback** - Automatic fallback to default language
- **Plugin Integration** - Multiple plugins can provide translations
- **Message Formatting** - Automatic parsing of formatting tags

## Setup

### 1. Create Language Files

Create JSON files in `src/main/resources/lang/{language}/*.json`:

**`src/main/resources/lang/en/command.json`:**
```json
{
  "command.usage": "Usage: /{command} {args}",
  "command.language.set": "Language set to {language}",
  "command.language.available": "Available languages: {languages}"
}
```

**`src/main/resources/lang/de/command.json`:**
```json
{
  "command.usage": "Verwendung: /{command} {args}",
  "command.language.set": "Sprache auf {language} gesetzt",
  "command.language.available": "Verfügbare Sprachen: {languages}"
}
```

### 2. Initialize LocalizationService

```java
import dev.spacetivity.tobi.hylib.hytale.api.HytaleProvider;
import dev.spacetivity.tobi.hylib.hytale.api.localization.LocalizationService;

public class MyPlugin extends JavaPlugin {
    
    private LocalizationService localizationService;
    
    @Override
    protected void setup() {
        super.setup();
        
        HytaleApi api = HytaleProvider.getApi();
        this.localizationService = api.getLocalizationService();
        
        // Register plugin's language source
        localizationService.registerLanguageSource(getClass().getClassLoader());
    }
}
```

## Using Translations

### Simple Translation

```java
import dev.spacetivity.tobi.hylib.hytale.api.localization.LangKey;
import dev.spacetivity.tobi.hylib.hytale.api.localization.Lang;
import com.hypixel.hytale.server.core.Message;

// Create LangKey
LangKey key = LangKey.of("command.usage");

// Translate (with default language)
Message message = localizationService.translate(key);

// Translate (with specific language)
Message message = localizationService.translate(key, Lang.of("de"));
```

### With Placeholders

```java
import dev.spacetivity.tobi.hylib.hytale.api.localization.Placeholder;

// Define placeholders
Placeholder commandPlaceholder = Placeholder.of("command", "help");
Placeholder argsPlaceholder = Placeholder.of("args", "<player>");

// Translate with placeholders
LangKey key = LangKey.of("command.usage");
Message message = localizationService.translate(
    key,
    commandPlaceholder,
    argsPlaceholder
);
```

### Raw String (without Message Formatting)

```java
// Translation as String (without Message parsing)
String translation = localizationService.getRawTranslation(
    LangKey.of("command.usage"),
    Lang.of("en"),
    Placeholder.of("command", "help")
);
```

## Available Languages

### Get Default Language

```java
Lang defaultLang = localizationService.getDefaultLanguage();
```

### Get Available Languages

```java
Set<Lang> availableLangs = localizationService.getAvailableLanguages();
```

### Check Language

```java
boolean isAvailable = localizationService.isLanguageAvailable(Lang.of("de"));
boolean hasKey = localizationService.hasKey(LangKey.of("command.usage"), Lang.of("en"));
```

## Placeholders

### Create Placeholder

```java
// Simple placeholder
Placeholder namePlaceholder = Placeholder.of("name", "John");

// Multiple placeholders
Placeholder namePlaceholder = Placeholder.of("name", "John");
Placeholder agePlaceholder = Placeholder.of("age", "25");
```

### Placeholder in JSON

```json
{
  "player.info": "Player {name} is {age} years old"
}
```

### Use Placeholder

```java
LangKey key = LangKey.of("player.info");
Message message = localizationService.translate(
    key,
    Placeholder.of("name", "John"),
    Placeholder.of("age", "25")
);
```

## Reload

### Reload Language Files

```java
// Reload all language files
localizationService.reload();
```

**Note:** Errors during reload are logged, existing translations remain available.

## Plugin Integration

### Register Multiple Plugins

```java
// Plugin 1
localizationService.registerLanguageSource(plugin1ClassLoader);

// Plugin 2
localizationService.registerLanguageSource(plugin2ClassLoader);
```

**Important:** Later registered sources override existing keys!

## Lang Class

### Creating Lang Objects

```java
// Create Lang from ISO 639-1 language code
Lang english = Lang.of("en");
Lang german = Lang.of("de");
Lang french = Lang.of("fr");
Lang spanish = Lang.of("es");
// ... any ISO 639-1 language code
```

### Common Language Codes

- `"en"` - English
- `"de"` - German
- `"fr"` - French
- `"es"` - Spanish
- `"it"` - Italian
- `"pt"` - Portuguese
- `"ru"` - Russian
- `"zh"` - Chinese
- `"ja"` - Japanese
- `"ko"` - Korean

## Best Practices

1. **LangKey as Constants** - Define LangKeys as `public static final`
2. **Validate Placeholders** - Ensure all placeholders are present
3. **Use Fallback** - Use the default language as fallback
4. **Message Formatting** - Use formatting tags in translations
5. **Plugin Namespace** - Use plugin-specific key prefixes

## Example: Complete Integration

```java
public class MyPlugin extends JavaPlugin {
    
    private LocalizationService localizationService;
    
    // LangKeys as constants
    private static final LangKey COMMAND_USAGE = LangKey.of("command.usage");
    private static final LangKey LANGUAGE_SET = LangKey.of("command.language.set");
    
    @Override
    protected void setup() {
        super.setup();
        
        HytaleApi api = HytaleProvider.getApi();
        this.localizationService = api.getLocalizationService();
        
        // Register language source
        localizationService.registerLanguageSource(getClass().getClassLoader());
    }
    
    public void sendUsageMessage(PlayerRef player, String command) {
        Message message = localizationService.translate(
            COMMAND_USAGE,
            Placeholder.of("command", command),
            Placeholder.of("args", "<player>")
        );
        player.sendMessage(message);
    }
    
    public void sendLanguageSetMessage(PlayerRef player, Lang lang) {
        Message message = localizationService.translate(
            LANGUAGE_SET,
            Placeholder.of("language", lang.getCode())
        );
        player.sendMessage(message);
    }
}
```

## Next Steps

- **[Message Formatting](Message-Formatting)** - Formatted messages with tags
- **[Player Management](Player-Management)** - Player language preferences
