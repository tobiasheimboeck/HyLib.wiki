# HyLib Wiki

Welcome to the HyLib Wiki! This documentation will help you use HyLib effectively in your Hytale server plugins.

## What is HyLib?

HyLib is a comprehensive utility library for Hytale server plugin development. It provides:

- **Type-Safe Database Operations** - Fluent Builder API with Compile-Time Safety
- **SQL Injection Protection** - Validated identifiers prevent common security vulnerabilities
- **Flexible Configuration Management** - Type-safe Config API with Fluent DSL
- **Multi-Language Localization** - Translation system with multiple languages
- **Rich Message Formatting** - Parse and render formatted messages (colors, gradients, formatting)
- **Player Management** - Integrated player service with database integration

## Quick Start

1. **[Installation](Installation)** - Set up and configure HyLib
2. **[Database Guide](Database-Guide)** - Database connections and queries
3. **[Configuration Guide](Configuration-Guide)** - Create type-safe configurations
4. **[Localization Guide](Localization-Guide)** - Implement multi-language support

## Documentation

### Database Module

- **[Database Guide](Database-Guide)** - Overview of the Database API
- **[SQL Query Builder](SQL-Query-Builder)** - Create type-safe SQL queries
- **[Repository Pattern](Repository-Pattern)** - Repositories for database operations
- **[Cache System](Cache-System)** - In-Memory caching

### Hytale Module

- **[Configuration Guide](Configuration-Guide)** - Type-safe configurations with CodecBuilder
- **[Localization Guide](Localization-Guide)** - Multi-language support and translations
- **[Message Formatting](Message-Formatting)** - Formatted messages with tags
- **[Player Management](Player-Management)** - Player data and language preferences

## Architecture

HyLib follows a modular architecture:

- **Database Modules**: Independent of Hytale, usable in any Java application
- **Hytale Modules**: Built on database modules, adds Hytale-specific functionality
- **Provider Pattern**: Central registries (`DatabaseProvider`, `HytaleProvider`) for dependency injection
- **Repository Pattern**: Base repository class with automatic CRUD operations

## Modules

- **`database-api`**: Core interfaces, Query Builder, RowMapper (no Hytale dependencies)
- **`database-common`**: Standard implementations (MariaDB Connector, Connection Handler)
- **`hytale-api`**: Hytale-specific API interfaces (Codec Builder, Localization, Messages)
- **`hytale-common`**: Implementations (Codec Builder, JSON Language Loader, Message Parser)
- **`hylib-runtime-hytale`**: Complete Hytale plugin combining both APIs

## Requirements

- **Java 21+**
- **Hytale Server** (for Hytale modules)
- **MariaDB** (for database functionality)
- **Gradle 8.0+** (for builds)

## Support

- **GitHub Issues**: [Report bugs or request features](https://github.com/Spacetivity/HyLib/issues)
- **Discord**: Join our [Discord Server](https://discord.spacetivity.dev) for community support

## Credits

Developed by **Spacetivity** — Tobias Heimböck-Kramesberger (DeveloperTobi)
