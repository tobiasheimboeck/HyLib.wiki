# Installation

This guide explains how to set up and use HyLib in your project.

## Prerequisites

- **Java 21+**
- **Gradle 8.0+**
- **GitHub Personal Access Token** (for GitHub Packages access)
- **Hytale Server** (for Hytale modules)

## Step 1: Add GitHub Packages Repository

Add the GitHub Packages repository to your `build.gradle.kts`:

```kotlin
repositories {
    mavenCentral()
    
    // Hytale Maven Repositories
    maven {
        name = "hytale-release"
        url = uri("https://maven.hytale.com/release")
    }
    maven {
        name = "hytale-pre-release"
        url = uri("https://maven.hytale.com/pre-release")
    }
    
    // GitHub Packages Repository
    maven {
        name = "GitHubPackages"
        url = uri("https://maven.pkg.github.com/Spacetivity/HyLib")
        credentials {
            username = project.findProperty("github.username") as String? 
                ?: System.getenv("GITHUB_ACTOR")
            password = project.findProperty("github.token") as String? 
                ?: System.getenv("GITHUB_TOKEN")
        }
    }
}
```

**Important:** Replace `Spacetivity/HyLib` with the actual owner/repository name if different.

## Step 2: Set Up Authentication

GitHub Packages requires authentication. You have two options:

### Option A: gradle.properties (Recommended for local development)

Create a `gradle.properties` file in the project root:

```properties
github.username=your-github-username
github.token=ghp_your_personal_access_token_here
```

**Important:** `gradle.properties` should be in `.gitignore` and not committed!

### Option B: Environment Variables

```bash
# Linux/Mac
export GITHUB_ACTOR=your-github-username
export GITHUB_TOKEN=ghp_your_personal_access_token_here

# Windows (PowerShell)
$env:GITHUB_ACTOR="your-github-username"
$env:GITHUB_TOKEN="ghp_your_personal_access_token_here"

# Windows (CMD)
set GITHUB_ACTOR=your-github-username
set GITHUB_TOKEN=ghp_your_personal_access_token_here
```

### Create GitHub Token

1. Go to: https://github.com/settings/tokens
2. Click "Generate new token (classic)"
3. Select the `read:packages` permission (and optionally `write:packages` for publishing)
4. Copy the generated token (starts with `ghp_`)

## Step 3: Add Dependencies

Add the required HyLib modules to your `build.gradle.kts`:

```kotlin
dependencies {
    // Database API (Hytale-independent)
    implementation("dev.spacetivity.tobi.hylib.database:database-api:VERSION")
    implementation("dev.spacetivity.tobi.hylib.database:database-common:VERSION")
    
    // Hytale API (for Hytale-specific features)
    implementation("dev.spacetivity.tobi.hylib.hytale:hytale-api:VERSION")
    implementation("dev.spacetivity.tobi.hylib.hytale:hytale-common:VERSION")
    
    // Hytale Server (for BuilderCodec and Config)
    compileOnly("com.hypixel.hytale:Server:2026.01.22-6f8bdbdc4")
    
    // Lombok (optional, but recommended)
    compileOnly("org.projectlombok:lombok:1.18.30")
    annotationProcessor("org.projectlombok:lombok:1.18.30")
}
```

**Replace `VERSION`** with the desired version (e.g., `1.0.0`).

Available versions can be found at:
`https://github.com/Spacetivity/HyLib/packages`

## Step 4: Synchronize Project

After adding the dependencies:

1. **Gradle Sync** (in your IDE)
2. Or manually: `./gradlew build --refresh-dependencies`

## Complete Example

Here is a complete `build.gradle.kts` example:

```kotlin
plugins {
    id("java")
    id("java-library")
}

group = "your.plugin.package"
version = "1.0.0"

repositories {
    mavenCentral()
    
    maven {
        name = "hytale-release"
        url = uri("https://maven.hytale.com/release")
    }
    maven {
        name = "hytale-pre-release"
        url = uri("https://maven.hytale.com/pre-release")
    }
    maven {
        name = "GitHubPackages"
        url = uri("https://maven.pkg.github.com/Spacetivity/HyLib")
        credentials {
            username = project.findProperty("github.username") as String? 
                ?: System.getenv("GITHUB_ACTOR")
            password = project.findProperty("github.token") as String? 
                ?: System.getenv("GITHUB_TOKEN")
        }
    }
}

dependencies {
    // HyLib Database Modules
    implementation("dev.spacetivity.tobi.hylib.database:database-api:1.0.0")
    implementation("dev.spacetivity.tobi.hylib.database:database-common:1.0.0")
    
    // HyLib Hytale Modules
    implementation("dev.spacetivity.tobi.hylib.hytale:hytale-api:1.0.0")
    implementation("dev.spacetivity.tobi.hylib.hytale:hytale-common:1.0.0")
    
    // Hytale Server
    compileOnly("com.hypixel.hytale:Server:2026.01.22-6f8bdbdc4")
    
    // Lombok
    compileOnly("org.projectlombok:lombok:1.18.30")
    annotationProcessor("org.projectlombok:lombok:1.18.30")
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}
```

## Next Steps

After installation:

1. **[Database Guide](Database-Guide)** - Set up database connections
2. **[Configuration Guide](Configuration-Guide)** - Create your first configuration
3. **[Localization Guide](Localization-Guide)** - Add multi-language support

## Troubleshooting

### "Could not resolve dependency"

- Make sure your GitHub token is correct and has the `read:packages` permission
- Check if the repository name is correct (`Spacetivity/HyLib`)
- Try `./gradlew build --refresh-dependencies`

### "Authentication failed"

- Check your `gradle.properties` or environment variables
- Make sure the token hasn't expired
- Token must start with `ghp_`

### "Package not found"

- Check if the version exists: `https://github.com/Spacetivity/HyLib/packages`
- Make sure you have access to the repository (for private repos)
