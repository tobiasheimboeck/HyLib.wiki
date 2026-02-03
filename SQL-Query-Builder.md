# SQL Query Builder

The SQL Query Builder provides a type-safe, fluent API for SQL queries with automatic SQL injection protection.

## Overview

The `SqlBuilder` supports:

- **SELECT** queries with JOINs, WHERE, ORDER BY, LIMIT
- **INSERT** queries
- **UPDATE** queries with WHERE
- **DELETE** queries with WHERE

All queries use:
- Validated Table and Column identifiers
- Parameterized Statements (PreparedStatement) for all values
- No string concatenation for user input

## Basics

### Create Table and Column

```java
import dev.spacetivity.tobi.hylib.database.api.connection.impl.sql.*;

// Define table
Table usersTable = Table.of("users");

// Define columns
Column idCol = Column.of("id");
Column nameCol = Column.of("name");
Column emailCol = Column.of("email");
```

**Important:** Always use `Table.of()` and `Column.of()` instead of strings directly!

## SELECT Queries

### Simple SELECT Query

```java
import dev.spacetivity.tobi.hylib.database.api.connection.impl.sql.builder.*;

BuiltQuery query = SqlBuilder.select(idCol, nameCol, emailCol)
    .from(usersTable)
    .build();
```

### SELECT with WHERE

```java
BuiltQuery query = SqlBuilder.select(idCol, nameCol)
    .from(usersTable)
    .where(idCol, 123)
    .build();
```

### SELECT with Multiple WHERE Conditions

```java
BuiltQuery query = SqlBuilder.select(idCol, nameCol)
    .from(usersTable)
    .where(idCol, 123)
    .where(nameCol, "John")
    .build();
// Generates: WHERE id = ? AND name = ?
```

### SELECT with ORDER BY

```java
BuiltQuery query = SqlBuilder.select(idCol, nameCol)
    .from(usersTable)
    .orderBy(nameCol, true)  // true = ASC, false = DESC
    .build();
```

### SELECT with LIMIT

```java
BuiltQuery query = SqlBuilder.select(idCol, nameCol)
    .from(usersTable)
    .limit(10)
    .build();
```

### SELECT with JOINs

```java
Table postsTable = Table.of("posts");
Column userIdCol = Column.of("user_id");
Column titleCol = Column.of("title");

BuiltQuery query = SqlBuilder.select(
        usersTable, nameCol,
        postsTable, titleCol
    )
    .from(usersTable)
    .innerJoin(postsTable, userIdCol, idCol)
    .where(usersTable, idCol, 123)
    .build();
```

### JOIN Types

```java
// INNER JOIN
.innerJoin(postsTable, userIdCol, idCol)

// LEFT JOIN
.leftJoin(postsTable, userIdCol, idCol)

// RIGHT JOIN
.rightJoin(postsTable, userIdCol, idCol)
```

### Qualified WHERE for JOINs

When using JOINs, you must specify the table:

```java
BuiltQuery query = SqlBuilder.select(
        usersTable, nameCol,
        postsTable, titleCol
    )
    .from(usersTable)
    .innerJoin(postsTable, userIdCol, idCol)
    // Qualified WHERE: table.column = value
    .where(usersTable, idCol, 123)
    .where(postsTable, titleCol, "My Post")
    .build();
```

## INSERT Queries

### Simple INSERT

```java
BuiltQuery insert = SqlBuilder.insertInto(usersTable)
    .value(idCol, 123)
    .value(nameCol, "John")
    .value(emailCol, "john@example.com")
    .build();
```

### Execute INSERT

```java
// With Repository
executeUpdate(insert);

// Or directly with Connection
try (PreparedStatement stmt = connection.prepareStatement(insert.sql())) {
    for (int i = 0; i < insert.params().size(); i++) {
        stmt.setObject(i + 1, insert.params().get(i));
    }
    stmt.executeUpdate();
}
```

## UPDATE Queries

### Simple UPDATE

```java
BuiltQuery update = SqlBuilder.update(usersTable)
    .set(nameCol, "Jane")
    .set(emailCol, "jane@example.com")
    .where(idCol, 123)
    .build();
```

**Important:** UPDATE should always have a WHERE clause!

### UPDATE with Multiple SET Clauses

```java
BuiltQuery update = SqlBuilder.update(usersTable)
    .set(nameCol, "Jane")
    .set(emailCol, "jane@example.com")
    .where(idCol, 123)
    .build();
```

## DELETE Queries

### Simple DELETE

```java
BuiltQuery delete = SqlBuilder.deleteFrom(usersTable)
    .where(idCol, 123)
    .build();
```

**Important:** DELETE should always have a WHERE clause!

### DELETE with Multiple Conditions

```java
BuiltQuery delete = SqlBuilder.deleteFrom(usersTable)
    .where(idCol, 123)
    .where(nameCol, "John")
    .build();
```

## Execute Query

### With Repository

```java
// SELECT Query
List<User> users = query(query, this::deserializeResultSet);

// INSERT/UPDATE/DELETE Query
executeUpdate(insert);
```

### Directly with Connection

```java
import java.sql.*;

// SELECT Query
try (PreparedStatement stmt = connection.prepareStatement(query.sql())) {
    // Bind parameters
    for (int i = 0; i < query.params().size(); i++) {
        stmt.setObject(i + 1, query.params().get(i));
    }
    
    // Execute query
    try (ResultSet rs = stmt.executeQuery()) {
        while (rs.next()) {
            // Process ResultSet
        }
    }
}

// INSERT/UPDATE/DELETE Query
try (PreparedStatement stmt = connection.prepareStatement(query.sql())) {
    // Bind parameters
    for (int i = 0; i < query.params().size(); i++) {
        stmt.setObject(i + 1, query.params().get(i));
    }
    
    // Execute query
    int rowsAffected = stmt.executeUpdate();
}
```

## Complex Examples

### JOIN with Multiple Tables

```java
Table usersTable = Table.of("users");
Table postsTable = Table.of("posts");
Table commentsTable = Table.of("comments");

Column userIdCol = Column.of("user_id");
Column postIdCol = Column.of("post_id");
Column idCol = Column.of("id");

BuiltQuery query = SqlBuilder.select(
        usersTable, Column.of("name"),
        postsTable, Column.of("title"),
        commentsTable, Column.of("content")
    )
    .from(usersTable)
    .innerJoin(postsTable, userIdCol, idCol)
    .innerJoin(commentsTable, postIdCol, postsTable, Column.of("id"))
    .where(usersTable, idCol, 123)
    .build();
```

### Subquery (Manual)

For complex subqueries, you can manually combine `BuiltQuery`:

```java
BuiltQuery subquery = SqlBuilder.select(Column.of("user_id"))
    .from(postsTable)
    .where(Column.of("published"), true)
    .build();

// Use subquery as string (only for complex cases)
String sql = "SELECT * FROM users WHERE id IN (" + subquery.sql() + ")";
// Parameters must be manually combined
```

## SQL Injection Protection

The Query Builder automatically protects against SQL injection:

1. **Validated Identifiers**: Table and column names are validated
2. **Parameterized Statements**: All values are passed as parameters
3. **No String Concatenation**: User input is never directly inserted into SQL

### ❌ Wrong (SQL Injection possible)

```java
// NEVER do this!
String sql = "SELECT * FROM users WHERE id = " + userId;
```

### ✅ Correct (SQL Injection safe)

```java
BuiltQuery query = SqlBuilder.select(Column.of("*"))
    .from(Table.of("users"))
    .where(Column.of("id"), userId)
    .build();
```

## Best Practices

1. **Always use Table and Column objects** - Never use strings directly
2. **WHERE clauses for UPDATE/DELETE** - Prevents accidental mass updates
3. **Qualified WHERE for JOINs** - Specify the table
4. **Parameterized Statements** - Always use `BuiltQuery.params()`
5. **Repositories for Query Logic** - Encapsulate queries in repositories

## Next Steps

- **[Repository Pattern](Repository-Pattern)** - Encapsulate queries in repositories
- **[Database Guide](Database-Guide)** - Complete Database Guide
