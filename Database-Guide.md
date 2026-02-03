# Database Guide

The Database API of HyLib provides a type-safe, SQL-injection-safe interface for database operations with MariaDB.

## Overview

The Database module consists of:

- **DatabaseApi**: Central API for connections, cache, repositories, and executor
- **DatabaseConnectionHandler**: Manages database connections and connectors
- **SqlBuilder**: Type-safe SQL Query Builder
- **Repository Pattern**: Base repositories for CRUD operations
- **Cache System**: In-Memory caching for frequently used data

## Initialization

### 1. Create and Register DatabaseApi

```java
import dev.spacetivity.tobi.hylib.database.api.DatabaseProvider;
import dev.spacetivity.tobi.hylib.database.common.DatabaseApiImpl;

// Create DatabaseApi
DatabaseApiImpl dbApi = new DatabaseApiImpl();

// Register for global access
DatabaseProvider.register(dbApi);
```

### 2. Establish Database Connection

```java
import dev.spacetivity.tobi.hylib.database.api.DatabaseProvider;
import dev.spacetivity.tobi.hylib.database.api.connection.credentials.impl.MariaDbCredentials;

DatabaseApi api = DatabaseProvider.getApi();

// Create MariaDB credentials
MariaDbCredentials credentials = new MariaDbCredentials(
    "localhost",  // Hostname
    5520,         // Port
    "root",       // Username
    "game_db",    // Database
    "password"    // Password
);

// Establish connection
api.getDatabaseConnectionHandler().establishConnection(credentials);
```

### 3. Get Connection

```java
import dev.spacetivity.tobi.hylib.database.api.connection.DatabaseType;
import java.sql.Connection;

DatabaseApi api = DatabaseProvider.getApi();
DatabaseConnectionHandler handler = api.getDatabaseConnectionHandler();

// Get connector
MariaDbConnector connector = handler.getConnectorNullsafe(DatabaseType.MARIADB)
    .getSafeConnection();

// Get connection
Connection connection = connector.getConnection();
```

## SQL Query Builder

The `SqlBuilder` provides a type-safe, fluent API for SQL queries. See [SQL Query Builder](SQL-Query-Builder) for details.

### Example: SELECT Query

```java
import dev.spacetivity.tobi.hylib.database.api.connection.impl.sql.*;
import dev.spacetivity.tobi.hylib.database.api.connection.impl.sql.builder.*;

Table usersTable = Table.of("users");
Column idCol = Column.of("id");
Column nameCol = Column.of("name");

BuiltQuery query = SqlBuilder.select(idCol, nameCol)
    .from(usersTable)
    .where(idCol, 123)
    .build();
```

## Repository Pattern

Repositories provide an abstract layer for database operations. See [Repository Pattern](Repository-Pattern) for details.

### Example: Create Repository

```java
import dev.spacetivity.tobi.hylib.database.api.repository.impl.AbstractMariaDbRepository;
import dev.spacetivity.tobi.hylib.database.api.connection.DatabaseConnectionHandler;
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.SQLException;

public class UserRepository extends AbstractMariaDbRepository<User> {
    
    private static final Table USERS_TABLE = Table.of("users");
    private static final Column ID_COL = Column.of("id");
    private static final Column NAME_COL = Column.of("name");
    
    public UserRepository(DatabaseConnectionHandler db, Connection connection) {
        super(db, TableDefinition.create(
            connection,
            USERS_TABLE,
            SQLColumn.fromPrimary(ID_COL, SQLDataType.INTEGER),
            SQLColumn.from(NAME_COL, SQLDataType.VARCHAR)
        ));
    }
    
    @Override
    public User deserializeResultSet(ResultSet rs) throws SQLException {
        return new User(
            rs.getInt(ID_COL.name()),
            rs.getString(NAME_COL.name())
        );
    }
    
    @Override
    public void insert(User user) {
        BuiltQuery insert = SqlBuilder.insertInto(USERS_TABLE)
            .value(ID_COL, user.getId())
            .value(NAME_COL, user.getName())
            .build();
        executeUpdate(insert);
    }
}
```

## Cache System

The Cache System provides in-memory caching for frequently used data. See [Cache System](Cache-System) for details.

### Example: Create Cache

```java
import dev.spacetivity.tobi.hylib.database.api.cache.AbstractThreadSafeInMemoryCache;

public class UserCache extends AbstractThreadSafeInMemoryCache<String, User> {
    
    public UserCache() {
        super();
    }
}

// Use cache
DatabaseApi api = DatabaseProvider.getApi();
CacheLoader cacheLoader = api.getCacheLoader();

UserCache userCache = new UserCache();
cacheLoader.register(userCache);
```

## Asynchronous Operations

The DatabaseApi provides an ExecutorService for asynchronous operations:

```java
import java.util.concurrent.Future;

DatabaseApi api = DatabaseProvider.getApi();

// Execute task asynchronously
Future<?> future = api.execute(() -> {
    // Database operations here
    userRepository.insert(user);
});

// Wait for completion
future.get();
```

## Best Practices

1. **Always use Table and Column objects** - Never use strings directly in SQL
2. **Use PreparedStatements** - All values are automatically passed as parameters
3. **Repositories for Domain Logic** - Encapsulate database operations in repositories
4. **Cache for frequently used data** - Reduce database access
5. **Asynchronous operations for long tasks** - Use the ExecutorService

## Next Steps

- **[SQL Query Builder](SQL-Query-Builder)** - Detailed Query Builder documentation
- **[Repository Pattern](Repository-Pattern)** - Repository implementation
- **[Cache System](Cache-System)** - Caching strategies
