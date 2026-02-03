# Player Management

The HyPlayerService provides management of player data, language preferences, and online/offline status.

## Overview

The HyPlayerService supports:

- **Online/Offline Players** - Management of online and offline players
- **Language Preferences** - Player-specific language preferences
- **Database Integration** - Automatic database synchronization
- **Caching** - In-memory caching for fast access
- **ECS Integration** - Synchronization with Hytale ECS Store

## Setup

### Initialize HyPlayerService

```java
import dev.spacetivity.tobi.hylib.hytale.api.HytaleProvider;
import dev.spacetivity.tobi.hylib.hytale.api.player.HyPlayerService;

public class MyPlugin extends JavaPlugin {
    
    private HyPlayerService playerService;
    
    @Override
    protected void setup() {
        super.setup();
        
        HytaleApi api = HytaleProvider.getApi();
        this.playerService = api.getHyPlayerService();
    }
}
```

## Online Players

### Get Online Player

```java
import dev.spacetivity.tobi.hylib.hytale.api.player.HyPlayer;
import java.util.UUID;

// By UUID
UUID playerId = UUID.fromString("...");
HyPlayer player = playerService.getOnlineHyPlayer(playerId);

// By Username
HyPlayer player = playerService.getOnlineHyPlayer("PlayerName");

// By PlayerRef
HyPlayer player = playerService.getOnlineHyPlayer(playerRef);

// All Online Players
Set<HyPlayer> onlinePlayers = playerService.getOnlineHyPlayers();
```

### Check Online Status

```java
HyPlayer player = playerService.getOnlineHyPlayer(playerId);
if (player != null) {
    // Player is online
    Lang playerLang = player.getLanguage();
    String username = player.getUsername();
}
```

## Offline Players

### Get Offline Player

```java
import java.util.concurrent.CompletableFuture;

// By UUID (async)
CompletableFuture<HyPlayer> playerFuture = playerService.getOfflineHyPlayer(playerId);
playerFuture.thenAccept(player -> {
    if (player != null) {
        // Player found
    }
});

// By Username (async)
CompletableFuture<HyPlayer> playerFuture = playerService.getOfflineHyPlayer("PlayerName");

// All Offline Players (async)
CompletableFuture<List<HyPlayer>> playersFuture = playerService.getOfflineHyPlayers();
```

## Create Player

### Create New Player

```java
UUID playerId = UUID.fromString("...");
String username = "PlayerName";

// Create player (with default language)
playerService.createHyPlayer(playerId, username);
```

## Delete Player

### Delete Player

```java
UUID playerId = UUID.fromString("...");

// Delete player (from database and cache)
playerService.deleteHyPlayer(playerId);
```

## Language Preferences

### Change Language

```java
import dev.spacetivity.tobi.hylib.hytale.api.localization.Lang;

UUID playerId = UUID.fromString("...");
Lang newLang = Lang.of("de");

// Change language (database + cache)
playerService.changeLanguage(playerId, newLang);
```

### Synchronize Language with ECS

```java
import com.hypixel.hytale.component.Ref;
import com.hypixel.hytale.component.Store;
import com.hypixel.hytale.server.core.universe.world.storage.EntityStore;

UUID playerId = UUID.fromString("...");
Lang newLang = Lang.of("de");
Ref<EntityStore> playerRef = ...;
Store<EntityStore> store = ...;

// Change language and synchronize with ECS
playerService.setLanguageAndSync(playerId, newLang, playerRef, store);
```

### Get Player Language

```java
HyPlayer player = playerService.getOnlineHyPlayer(playerId);
if (player != null) {
    Lang playerLang = player.getLanguage();
    
    // Use with Localization
    Message message = localizationService.translate(
        LangKey.of("welcome"),
        playerLang
    );
}
```

## Change Username

### Update Username

```java
UUID playerId = UUID.fromString("...");
String newUsername = "NewPlayerName";

// Change username (database + cache)
playerService.changeUsername(playerId, newUsername);
```

## Caching

### Load and Cache Player

```java
import java.util.function.Consumer;

UUID playerId = UUID.fromString("...");

// Load player and automatically cache
playerService.loadHyPlayer(playerId, player -> {
    if (player != null) {
        // Player loaded and cached
    }
});
```

### Manually Cache Player

```java
HyPlayer player = ...; // Player object

// Manually cache player
playerService.cacheHyPlayer(playerId, player);
```

### Remove Player from Cache

```java
UUID playerId = UUID.fromString("...");

// Remove player from cache
playerService.removeCachedHyPlayer(playerId);
```

## Player Listener

### Player Join/Leave Events

```java
import com.hypixel.hytale.server.core.event.events.player.PlayerReadyEvent;
import com.hypixel.hytale.server.core.event.events.player.PlayerDisconnectEvent;

@EventHandler
public void onPlayerReady(PlayerReadyEvent event) {
    PlayerRef playerRef = event.getPlayerRef();
    UUID playerId = playerRef.getUniqueId();
    
    // Load and cache player
    playerService.loadHyPlayer(playerId, player -> {
        if (player != null) {
            // Player ready
            Lang playerLang = player.getLanguage();
        }
    });
}

@EventHandler
public void onPlayerDisconnect(PlayerDisconnectEvent event) {
    PlayerRef playerRef = event.getPlayerRef();
    UUID playerId = playerRef.getUniqueId();
    
    // Remove player from cache (optional)
    playerService.removeCachedHyPlayer(playerId);
}
```

## Example: Complete Integration

```java
public class PlayerManager {
    
    private final HyPlayerService playerService;
    private final LocalizationService localizationService;
    
    public PlayerManager(HyPlayerService playerService, LocalizationService localizationService) {
        this.playerService = playerService;
        this.localizationService = localizationService;
    }
    
    public void sendWelcomeMessage(PlayerRef playerRef) {
        UUID playerId = playerRef.getUniqueId();
        
        // Get online player
        HyPlayer player = playerService.getOnlineHyPlayer(playerRef);
        if (player == null) {
            // If not online, load from database
            playerService.loadHyPlayer(playerId, loadedPlayer -> {
                if (loadedPlayer != null) {
                    sendWelcomeMessage(playerRef, loadedPlayer);
                }
            });
            return;
        }
        
        sendWelcomeMessage(playerRef, player);
    }
    
    private void sendWelcomeMessage(PlayerRef playerRef, HyPlayer player) {
        Lang playerLang = player.getLanguage();
        LangKey welcomeKey = LangKey.of("welcome");
        
        Message message = localizationService.translate(
            welcomeKey,
            playerLang,
            Placeholder.of("player", player.getUsername())
        );
        
        playerRef.sendMessage(message);
    }
    
    public void changePlayerLanguage(PlayerRef playerRef, Lang newLang) {
        UUID playerId = playerRef.getUniqueId();
        
        // Change language and synchronize with ECS
        Store<EntityStore> store = ...; // Get store
        playerService.setLanguageAndSync(playerId, newLang, playerRef, store);
        
        // Send confirmation message
        LangKey key = LangKey.of("command.language.set");
        Message message = localizationService.translate(
            key,
            newLang,
            Placeholder.of("language", newLang.getCode())
        );
        playerRef.sendMessage(message);
    }
}
```

## Best Practices

1. **Prefer Online Players** - Use `getOnlineHyPlayer()` for better performance
2. **Async for Offline** - Use `getOfflineHyPlayer()` for offline access
3. **Use Cache** - Players are automatically cached
4. **Language Preferences** - Store player language for personalized messages
5. **ECS Synchronization** - Use `setLanguageAndSync()` for ECS integration

## Next Steps

- **[Localization Guide](Localization-Guide)** - Implement multi-language support
- **[Message Formatting](Message-Formatting)** - Send formatted messages
