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

**Important:** GitHub Packages requires authentication even for public packages. **Each user needs to create their own GitHub token** - tokens cannot be shared. This is a GitHub design decision, not a HyLib requirement.

### Create Your GitHub Token

1. Go to [GitHub Settings > Developer settings > Personal access tokens](https://github.com/settings/tokens)
2. Click "Generate new token (classic)"
3. Give it a name (e.g., "HyLib Packages")
4. Select the `read:packages` permission
5. Click "Generate token"
6. Copy the token (starts with `ghp_`) - **you won't see it again!**

### Configure Your Project

Create a `gradle.properties` file in the project root:

```properties
github.username=your-github-username
github.token=ghp_your_personal_access_token_here
```

**Important:** 
- `gradle.properties` should be in `.gitignore` and **never committed**!
- Each developer needs their own token

**Note:** Even though the HyLib repository is public, GitHub Packages requires authentication for all package downloads. Each developer needs their own token with `read:packages` permission.

## Step 3: Add Dependencies

Add the required HyLib modules to your `build.gradle.kts`:

```kotlin
dependencies {
    // Database API (Hytale-independent)
    implementation("dev.spacetivity.tobi.hylib.database:database-api:VERSION")
    
    // Database Common - Only needed if hylib-runtime-hytale plugin is NOT installed on the server
    // If the runtime plugin is installed, you only need database-api
    // implementation("dev.spacetivity.tobi.hylib.database:database-common:VERSION")
    
    // Hytale API (for Hytale-specific features)
    implementation("dev.spacetivity.tobi.hylib.hytale:hytale-api:VERSION")
    
    // Hytale Common - Only needed if hylib-runtime-hytale plugin is NOT installed on the server
    // If the runtime plugin is installed, you only need hytale-api
    // implementation("dev.spacetivity.tobi.hylib.hytale:hytale-common:VERSION")
    
    // Hytale Server (for BuilderCodec and Config)
    compileOnly("com.hypixel.hytale:Server:2026.01.22-6f8bdbdc4")
    
    // Lombok (optional, but recommended)
    compileOnly("org.projectlombok:lombok:1.18.30")
    annotationProcessor("org.projectlombok:lombok:1.18.30")
}
```

**Important:** 
- If you have the `hylib-runtime-hytale` plugin installed on your server, you **only need** the API modules (`database-api` and `hytale-api`). The runtime plugin already provides all implementations (`database-common` and `hytale-common`).
- Only add `database-common` and `hytale-common` if you're running HyLib without the runtime plugin.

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
    // Note: database-common is not needed if hylib-runtime-hytale plugin is installed on the server
    
    // HyLib Hytale Modules
    implementation("dev.spacetivity.tobi.hylib.hytale:hytale-api:1.0.0")
    // Note: hytale-common is not needed if hylib-runtime-hytale plugin is installed on the server
    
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

- Make sure you have created your own GitHub token (each user needs their own)
- Verify the token has the `read:packages` permission
- Check if the repository name is correct (`Spacetivity/HyLib`)
- Try `./gradlew build --refresh-dependencies`

### "Authentication failed"

- Check your `gradle.properties` or environment variables
- Make sure you're using your own token (not someone else's)
- Verify the token hasn't expired
- Token must start with `ghp_`
- Make sure `gradle.properties` is in the correct location (project root)

### "Package not found"

- Check if the version exists: `https://github.com/Spacetivity/HyLib/packages`
- Verify your token has `read:packages` permission
- Make sure you're authenticated correctly

### "Why do I need a token for a public repository?"

This is a GitHub Packages limitation - even public packages require authentication. Each developer needs to create their own token with `read:packages` permission. This is a one-time setup per developer.
