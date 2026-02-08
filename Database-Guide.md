# Database Guide

The Database API of HyLib provides a type-safe, SQL-injection-safe interface for database operations with MariaDB.

## Overview

The Database module consists of:

- **DatabaseApi**: Central API for connections, cache, repositories, executor, and scheduler
- **DatabaseConnectionHandler**: Manages database connections and connectors
- **SqlBuilder**: Type-safe SQL Query Builder
- **Repository Pattern**: Base repositories for CRUD operations
- **Cache System**: In-Memory caching for frequently used data
- **TaskScheduler**: Scheduler for delayed and periodic task execution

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

## Task Scheduler

The DatabaseApi provides a `TaskScheduler` for delayed and periodic task execution. The scheduler uses dedicated threads for scheduling while delegating actual task execution to the executor service (typically virtual threads).

### Get Scheduler

```java
import dev.spacetivity.tobi.hylib.database.api.DatabaseProvider;
import dev.spacetivity.tobi.hylib.database.api.scheduler.TaskScheduler;
import dev.spacetivity.tobi.hylib.database.api.scheduler.ScheduledTask;

DatabaseApi api = DatabaseProvider.getApi();
TaskScheduler scheduler = api.getScheduler();
```

### Schedule Task with Delay

Schedule a task to execute once after a specified delay:

```java
import java.time.Duration;

// Schedule task to run after 5 seconds
ScheduledTask task = scheduler.schedule(() -> {
    System.out.println("Task executed after delay");
}, Duration.ofSeconds(5));

// Cancel the task if needed
task.cancel();
```

### Schedule Task at Specific Time

Schedule a task to execute at a specific point in time:

```java
import java.time.Instant;

// Schedule task to run at a specific time
Instant executionTime = Instant.now().plusSeconds(10);
ScheduledTask task = scheduler.scheduleAtTime(() -> {
    System.out.println("Task executed at scheduled time");
}, executionTime);
```

### Schedule Recurring Task (Fixed Rate)

Schedule a task to execute repeatedly at a fixed rate:

```java
// Execute every 5 seconds, starting after 2 seconds
ScheduledTask task = scheduler.scheduleAtFixedRate(
    () -> {
        System.out.println("Recurring task executed");
    },
    Duration.ofSeconds(2),  // Initial delay
    Duration.ofSeconds(5)   // Period between executions
);
```

### Schedule Recurring Task (Fixed Delay)

Schedule a task to execute repeatedly with a fixed delay between the end of one execution and the start of the next:

```java
// Execute with 3 seconds delay between executions
ScheduledTask task = scheduler.scheduleWithFixedDelay(
    () -> {
        System.out.println("Task executed");
        // If this takes 1 second, next execution starts 3 seconds after this completes
    },
    Duration.ofSeconds(1),  // Initial delay
    Duration.ofSeconds(3)    // Delay between executions
);
```

### Run Task Later (Auto-Remove)

Schedule a one-time task that is automatically removed after execution:

```java
// Task is automatically removed after execution
ScheduledTask task = scheduler.runTaskLater(() -> {
    System.out.println("Task executed and removed");
}, Duration.ofSeconds(5));
```

### Schedule at Time of Day

Schedule a task to execute at a specific time of day, repeating at a specified interval (e.g., daily, every 3 days):

```java
import java.time.LocalTime;
import java.time.Period;

// Schedule task to run daily at midnight (00:00)
ScheduledTask dailyTask = scheduler.scheduleAtTimeOfDay(
    LocalTime.of(0, 0),
    () -> {
        System.out.println("Daily task at midnight");
    }
);

// Schedule task to run every 3 days at 14:30
ScheduledTask periodicTask = scheduler.scheduleAtTimeOfDay(
    LocalTime.of(14, 30),
    Period.ofDays(3),
    () -> {
        System.out.println("Task every 3 days at 14:30");
    }
);

// Schedule task to run daily at 12:00 (noon)
ScheduledTask noonTask = scheduler.scheduleAtTimeOfDay(
    LocalTime.of(12, 0),
    () -> {
        System.out.println("Daily task at noon");
    }
);
```

**Note:** If the specified time has already passed today, the task will be scheduled for the next occurrence (e.g., tomorrow for daily tasks).

### Task Management

```java
// Get task by ID
ScheduledTask task = scheduler.getTask(123);

// Check if task is cancelled
if (task != null && !task.isCancelled()) {
    System.out.println("Task is still active");
}

// Get remaining delay
Duration remaining = scheduler.getRemainingDelay(123);
if (remaining != null) {
    System.out.println("Task will execute in: " + remaining);
}

// Get all scheduled tasks
Set<ScheduledTask> allTasks = scheduler.getAllTasks();

// Get task count
int count = scheduler.getTaskCount();

// Cancel specific task
scheduler.cancelTask(123);

// Cancel all tasks
scheduler.cancelAll();
```

### Complete Example

```java
import dev.spacetivity.tobi.hylib.database.api.DatabaseProvider;
import dev.spacetivity.tobi.hylib.database.api.scheduler.TaskScheduler;
import dev.spacetivity.tobi.hylib.database.api.scheduler.ScheduledTask;
import java.time.Duration;

DatabaseApi api = DatabaseProvider.getApi();
TaskScheduler scheduler = api.getScheduler();

// Schedule periodic database cleanup
ScheduledTask cleanupTask = scheduler.scheduleAtFixedRate(
    () -> {
        // Perform cleanup operations
        userRepository.deleteInactiveUsers();
        cacheLoader.clearExpiredEntries();
    },
    Duration.ofMinutes(5),  // Start after 5 minutes
    Duration.ofHours(1)      // Run every hour
);

// Later, cancel the cleanup task
cleanupTask.cancel();
```

## Best Practices

1. **Always use Table and Column objects** - Never use strings directly in SQL
2. **Use PreparedStatements** - All values are automatically passed as parameters
3. **Repositories for Domain Logic** - Encapsulate database operations in repositories
4. **Cache for frequently used data** - Reduce database access
5. **Asynchronous operations for long tasks** - Use the ExecutorService
6. **Use TaskScheduler for timed operations** - Schedule periodic tasks or delayed execution

## Next Steps

- **[SQL Query Builder](SQL-Query-Builder)** - Detailed Query Builder documentation
- **[Repository Pattern](Repository-Pattern)** - Repository implementation
- **[Cache System](Cache-System)** - Caching strategies
