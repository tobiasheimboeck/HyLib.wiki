# Message Formatting

The MessageParser converts formatted strings with tags into Hytale Message objects.

**Note:** HyLib uses [HyMessage](https://github.com/tobiasheimboeck/HyMessage) internally for message parsing. The `MessageParser` interface is provided by HyLib's API, but the implementation comes from HyMessage, which is bundled with HyLib.

## Overview

The MessageParser supports:

- **Colors** - Named colors and hex colors
- **Gradients** - Color transitions between multiple colors
- **Formatting** - Bold, Italic, Underline, Monospace
- **Links** - Clickable links
- **Nested Tags** - Nested formatting

## Basics

### Using MessageParser

HyLib uses [HyMessage](https://github.com/tobiasheimboeck/HyMessage) for message parsing. Access it directly:

```java
import dev.spacetivity.tobi.hymessage.api.HyMessages;
import com.hypixel.hytale.server.core.Message;

// Parse string with tags using HyMessage
String text = "<red>Hello</red> <bold>World</bold>";
Message message = HyMessages.parse(text);

// Send message
player.sendMessage(message);
```

Or use the MessageParser directly:

```java
import dev.spacetivity.tobi.hymessage.api.HyMessageProvider;
import dev.spacetivity.tobi.hymessage.api.message.MessageParser;
import com.hypixel.hytale.server.core.Message;

MessageParser parser = HyMessageProvider.getApi().getMessageParser();
String text = "<red>Hello</red> <bold>World</bold>";
Message message = parser.parse(text);
player.sendMessage(message);
```

## Colors

### Named Colors

```java
// Available Named Colors:
// black, dark_blue, dark_green, dark_aqua, dark_red, dark_purple,
// gold, gray, dark_gray, blue, green, aqua, red, light_purple,
// yellow, white

String text = "<red>Red Text</red>";
String text = "<blue>Blue Text</blue>";
String text = "<green>Green Text</green>";
```

### Hex Colors

```java
// Hex format: #RRGGBB
String text = "<color:#FF0000>Red Text</color>";
String text = "<color:#00FF00>Green Text</color>";
String text = "<color:#0000FF>Blue Text</color>";

// Short form
String text = "<c:#FF0000>Red Text</c>";
```

### Color Tag

```java
// With color tag
String text = "<color:red>Red Text</color>";
String text = "<color:#FF0000>Red Text</color>";

// Short form
String text = "<c:red>Red Text</c>";
```

## Gradients

### Simple Gradient

```java
// Gradient between two colors
String text = "<gradient:red:blue>Gradient Text</gradient>";

// Short form
String text = "<grnt:red:blue>Gradient Text</grnt>";
```

### Multi-Color Gradient

```java
// Gradient with multiple colors
String text = "<gradient:red:green:blue>Multi-Color Gradient</gradient>";
```

### Gradient with Hex Colors

```java
// Gradient with hex colors
String text = "<gradient:#FF0000:#00FF00:#0000FF>Gradient</gradient>";
```

## Formatting

### Bold

```java
String text = "<bold>Bold Text</bold>";
String text = "<b>Bold Text</b>";
```

### Italic

```java
String text = "<italic>Italic Text</italic>";
String text = "<i>Italic Text</i>";
String text = "<em>Italic Text</em>";
```

### Underline

```java
String text = "<underline>Underlined Text</underline>";
String text = "<u>Underlined Text</u>";
```

### Monospace

```java
String text = "<monospace>Monospace Text</monospace>";
String text = "<mono>Monospace Text</mono>";
```

## Combined Formatting

### Multiple Formatting

```java
// Bold + Red
String text = "<bold><red>Bold Red Text</red></bold>";

// Or nested
String text = "<red><bold>Bold Red Text</bold></red>";
```

### Reset Tag

```java
// Reset all formatting
String text = "<red>Red Text</red> <reset>Normal Text</reset>";

// Short form
String text = "<red>Red Text</red> <r>Normal Text</r>";
```

## Links

### Create Link

```java
// Link tag
String text = "<link:https://example.com>Click here</link>";

// Short form
String text = "<url:https://example.com>Click here</url>";
```

### Link with Formatting

```java
// Link with color
String text = "<link:https://example.com><blue>Click here</blue></link>";
```

## Complex Examples

### Combined Tags

```java
String text = "<gradient:red:blue><bold>Bold Gradient Text</bold></gradient>";
```

### Nested Formatting

```java
String text = "<red><bold>Red Bold</bold> <italic>Red Italic</italic></red>";
```

### With Localization

```java
// In Language File: command.usage = "<red>Usage:</red> /{command} {args}"
LangKey key = LangKey.of("command.usage");
Message message = localizationService.translate(
    key,
    Placeholder.of("command", "help"),
    Placeholder.of("args", "<player>")
);
// Result: <red>Usage:</red> /help <player>
```

## Available Tags

### Colors

- `<red>`, `<blue>`, `<green>`, etc. (Named Colors)
- `<color:...>` or `<c:...>` (Color Tag)
- `<gradient:...>` or `<grnt:...>` (Gradient Tag)

### Formatting

- `<bold>` or `<b>` (Bold)
- `<italic>` or `<i>` or `<em>` (Italic)
- `<underline>` or `<u>` (Underline)
- `<monospace>` or `<mono>` (Monospace)
- `<reset>` or `<r>` (Reset)

### Links

- `<link:...>` or `<url:...>` (Link)

## Best Practices

1. **Close Tags** - Close all opening tags
2. **Nesting** - Use nested tags for complex formatting
3. **Use Reset** - Use `<reset>` to reset formatting
4. **With Localization** - Combine with localization for multi-language messages
5. **Performance** - Parse messages once and cache them if needed

## Example: Complete Integration

```java
public class MessageService {
    
    private final MessageParser parser;
    
    public MessageService(MessageParser parser) {
        this.parser = parser;
    }
    
    public void sendWelcomeMessage(PlayerRef player) {
        String text = "<gradient:green:blue><bold>Welcome</bold></gradient> to the server!";
        Message message = parser.parse(text);
        player.sendMessage(message);
    }
    
    public void sendErrorMessage(PlayerRef player, String error) {
        String text = "<red><bold>Error:</bold></red> " + error;
        Message message = parser.parse(text);
        player.sendMessage(message);
    }
    
    public void sendLinkMessage(PlayerRef player) {
        String text = "Visit our website: <link:https://example.com><blue>Click here</blue></link>";
        Message message = parser.parse(text);
        player.sendMessage(message);
    }
}
```

## Next Steps

- **[Localization Guide](Localization-Guide)** - Implement multi-language support
- **[Player Management](Player-Management)** - Send player messages
