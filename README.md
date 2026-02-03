# GitHub Wiki Setup Guide

These files are prepared for the GitHub Wiki. To activate the wiki and use this documentation:

## Activate GitHub Wiki

1. Go to your repository on GitHub
2. Click **Settings** → **Features**
3. Enable **Wikis** (if not already enabled)
4. Click **Wiki** in the repository menu

## Upload Wiki Pages

The GitHub Wiki is a separate Git repository. You can upload pages in two ways:

### Option 1: Via GitHub Web Interface

1. Go to the Wiki tab of your repository
2. Click **Create the first page** or **New Page**
3. Copy the content from the corresponding `.md` files in this directory
4. Save the page

### Option 2: Via Git Clone

```bash
# Clone Wiki repository
git clone https://github.com/Spacetivity/HyLib.wiki.git

# Copy files
cp wiki/*.md HyLib.wiki/

# Commit and push
cd HyLib.wiki
git add .
git commit -m "Add wiki documentation"
git push origin master
```

## Wiki Structure

The following pages should be created:

1. **Home.md** - Main page with overview
2. **Installation.md** - Installation guide
3. **Database-Guide.md** - Database API guide
4. **SQL-Query-Builder.md** - SQL Query Builder documentation
5. **Repository-Pattern.md** - Repository Pattern guide
6. **Configuration-Guide.md** - Configuration API guide
7. **Localization-Guide.md** - Localization System guide
8. **Message-Formatting.md** - Message Formatting guide
9. **Player-Management.md** - Player Management guide
10. **Cache-System.md** - Cache System guide

## Page Order

Pages should be created in this order so links work:

1. Home.md (automatically used as start page)
2. Installation.md
3. Database-Guide.md
4. SQL-Query-Builder.md
5. Repository-Pattern.md
6. Cache-System.md
7. Configuration-Guide.md
8. Localization-Guide.md
9. Message-Formatting.md
10. Player-Management.md

## Update Links

After uploading pages, all internal links work automatically, as GitHub Wiki automatically converts Markdown links to Wiki links.

## Note

- File names in the wiki should be **without spaces** (e.g., `Database-Guide.md` instead of `Database Guide.md`)
- GitHub Wiki automatically supports Markdown links between pages
- The Home page is automatically used as the start page
