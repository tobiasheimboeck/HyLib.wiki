# Cache System

The Cache System provides in-memory caching for frequently used data to reduce database access.

## Overview

HyLib provides two cache implementations:

- **AbstractInMemoryCache** - Simple cache (not thread-safe)
- **AbstractThreadSafeInMemoryCache** - Thread-safe cache for multi-threaded environments

## Creating a Cache

### Thread-Safe Cache (Recommended)

```java
import dev.spacetivity.tobi.hylib.database.api.cache.AbstractThreadSafeInMemoryCache;

public class UserCache extends AbstractThreadSafeInMemoryCache<String, User> {
    
    public UserCache() {
        super();
    }
}
```

### Simple Cache

```java
import dev.spacetivity.tobi.hylib.database.api.cache.AbstractInMemoryCache;

public class UserCache extends AbstractInMemoryCache<String, User> {
    
    public UserCache() {
        super();
    }
}
```

## Using Cache

### Register Cache

```java
import dev.spacetivity.tobi.hylib.database.api.DatabaseProvider;
import dev.spacetivity.tobi.hylib.database.api.cache.CacheLoader;

DatabaseApi api = DatabaseProvider.getApi();
CacheLoader cacheLoader = api.getCacheLoader();

UserCache userCache = new UserCache();
cacheLoader.register(userCache);
```

### Cache Operations

```java
UserCache cache = new UserCache();

// Insert (adds or replaces)
cache.insert("user123", user);

// Update (only if key exists)
boolean updated = cache.update("user123", updatedUser);

// Get
User user = cache.getValue("user123");

// Remove
cache.remove("user123");
```

## Combining Cache with Repository

### Cache-Through Pattern

```java
public class CachedUserRepository {
    
    private final UserRepository repository;
    private final UserCache cache;
    
    public CachedUserRepository(UserRepository repository, UserCache cache) {
        this.repository = repository;
        this.cache = cache;
    }
    
    public User getUser(String id) {
        // First check cache
        User cached = cache.getValue(id);
        if (cached != null) {
            return cached;
        }
        
        // If not in cache, load from database
        User user = repository.getSync(UserRepository.ID_COL, Integer.parseInt(id));
        if (user != null) {
            // Store in cache
            cache.insert(id, user);
        }
        
        return user;
    }
    
    public void updateUser(User user) {
        // Update database
        repository.updateUser(user);
        
        // Update cache
        cache.update(user.getId().toString(), user);
    }
    
    public void deleteUser(String id) {
        // Delete from database
        repository.delete(UserRepository.ID_COL, Integer.parseInt(id));
        
        // Remove from cache
        cache.remove(id);
    }
}
```

### Cache-Aside Pattern

```java
public class CachedUserService {
    
    private final UserRepository repository;
    private final UserCache cache;
    
    public User getUser(String id) {
        // Check cache
        User cached = cache.getValue(id);
        if (cached != null) {
            return cached;
        }
        
        // Load from database
        User user = repository.getSync(UserRepository.ID_COL, Integer.parseInt(id));
        
        // Store in cache (if found)
        if (user != null) {
            cache.insert(id, user);
        }
        
        return user;
    }
    
    public void invalidateCache(String id) {
        cache.remove(id);
    }
    
    public void clearCache() {
        // Clear cache completely (if supported)
        // Or remove all keys individually
    }
}
```

## Cache Loader

The `CacheLoader` manages all registered caches:

```java
import dev.spacetivity.tobi.hylib.database.api.cache.CacheLoader;

DatabaseApi api = DatabaseProvider.getApi();
CacheLoader cacheLoader = api.getCacheLoader();

// Register cache
UserCache userCache = new UserCache();
cacheLoader.register(userCache);

// Get all caches
List<Cache<?, ?>> allCaches = cacheLoader.getCaches();
```

## Best Practices

1. **Thread-Safe for Multi-Thread** - Use `AbstractThreadSafeInMemoryCache` in multi-threaded environments
2. **Cache-Through Pattern** - For automatic caching on repository access
3. **Cache Invalidation** - Remove cache entries on updates/deletes
4. **TTL (Time-To-Live)** - Implement TTL for automatic expiration (if needed)
5. **Memory Management** - Monitor cache size for large datasets

## Example: Complete Cache

```java
import dev.spacetivity.tobi.hylib.database.api.cache.AbstractThreadSafeInMemoryCache;
import java.util.concurrent.TimeUnit;

public class UserCache extends AbstractThreadSafeInMemoryCache<String, User> {
    
    private final long ttlMillis;
    private final Map<String, Long> timestamps = new ConcurrentHashMap<>();
    
    public UserCache(long ttlMinutes) {
        super();
        this.ttlMillis = TimeUnit.MINUTES.toMillis(ttlMinutes);
    }
    
    @Override
    public void insert(String key, User value) {
        super.insert(key, value);
        timestamps.put(key, System.currentTimeMillis());
    }
    
    @Override
    public User getValue(String key) {
        Long timestamp = timestamps.get(key);
        if (timestamp != null && System.currentTimeMillis() - timestamp > ttlMillis) {
            // TTL expired
            remove(key);
            return null;
        }
        return super.getValue(key);
    }
    
    @Override
    public void remove(String key) {
        super.remove(key);
        timestamps.remove(key);
    }
}
```

## Next Steps

- **[Database Guide](Database-Guide)** - Complete Database Guide
- **[Repository Pattern](Repository-Pattern)** - Repository implementation with caching
