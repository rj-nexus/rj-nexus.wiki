RJ Nexus (formerly RJ CMS) is a free, open-source, self-hosted CMS built on Laravel. You download it, install it on your own hosting, and manage everything from the admin panel. You keep full ownership of your data and extend the system through isolated plugins and themes.

- Website: [rjnexus.org](https://rjnexus.org)
- Source: [github.com/rj-nexus/rj-nexus](https://github.com/rj-nexus/rj-nexus)
- Registry: [github.com/rj-nexus/rj-registration](https://github.com/rj-nexus/rj-registration)
- Changelog: [CHANGELOG.md](https://github.com/rj-nexus/rj-nexus/blob/main/CHANGELOG.md)
- RJBuilder changelog: [CHANGELOG.md](https://github.com/rj-nexus/rj-nexus/blob/main/resources/views/rjbuilder/CHANGELOG.md)
- Discussions: [github.com/orgs/rj-nexus/discussions](https://github.com/orgs/rj-nexus/discussions)
- Installation video: [YouTube](https://www.youtube.com/watch?v=BU4UXY2D3FU)
- Documentation: [https://rj-nexus.github.io/documents](https://rj-nexus.github.io/documents)

The latest version and the full list of changes are always in the Changelog and on the GitHub Releases page.

## Contents

1. [Overview](#overview)
2. [Requirements](#requirements)
3. [Installation](#installation)
4. [Updating](#updating)
5. [Themes](#themes)
6. [Plugins](#plugins)
7. [Publishing to the Registry](#publishing-to-the-registry)
8. [Caching](#caching)
9. [Security](#security)
10. [Multi-language](#multi-language)
11. [AI features](#ai-features)
12. [Admin tools](#admin-tools)
13. [Live demo](#live-demo)
14. [Troubleshooting](#troubleshooting)
15. [Contributing and releases](#contributing-and-releases)

---

## Overview

| Area | Details |
|---|---|
| Backend | Laravel 12, PHP 8.2+ |
| Frontend | Blade, Tailwind CSS v3, Alpine.js |
| Build tool | Vite |
| Database | MySQL |
| Authentication | Laravel Breeze with 2FA and email verification |
| Page builder | RJBuilder, a drag-and-drop builder with 80+ widgets for headers, footers, pages, popups, and blocks |
| AI | Free keyless AI for dashboard and search, plus OpenRouter (your own key) for SEO, code, and translation |
| Languages | 55 languages with per-language URLs, per-language slugs, and RTL support |
| Caching | Two layers: Response Cache and LiteSpeed LSCache |
| Media | Uploaded JPEG and PNG images are converted to WebP automatically |
| Roles | Fine-grained role-based access control for every admin section |
| Newsletter | Subscription collection and bulk email with queue support |
| Updates | One-click automatic updates for core, themes, and plugins with backup and rollback |

Tables, helper functions, routes, and constants use the `rj_` prefix.

---

## Requirements

- PHP 8.2 or newer
- MySQL database
- Writable `storage/` and `bootstrap/cache/` folders (permission 755)
- The PHP `ZipArchive` extension (used by installers and updaters)
- The PHP `GD` extension (used for WebP image optimization)
- Composer, only if you upgrade manually

The installer checks every requirement on its own **Requirements** step and shows a pass or fail mark for each item. You can fix a problem and press **Check** again without reloading the page.

---

## Installation

RJ Nexus installs on any shared hosting or VPS from the browser, without editing code.

### Fresh install

1. Upload the release ZIP to your hosting and extract it (for example into `public_html`).
2. Make sure the web root points to the `public/` folder. On shared hosting where that is not possible, the included root `.htaccess` protects the application files.
3. Open `install.php` in your browser (for example `https://yourdomain.com/install.php`) and follow the wizard.
4. The installer imports default pages, menus, and builder templates, so the site does not start empty.
5. When the wizard finishes, delete `install.php` and the `installer/` folder. The final page has a button for this.

### Installer steps

| # | Step | What it does |
|---|---|---|
| 1 | Language | Choose the installer language |
| 2 | Ecosystem | Short overview of RJ Nexus and the product roadmap |
| 3 | Intro | Five introduction slides |
| 4 | Requirements | Checks PHP version, extensions, and folder permissions |
| 5 | Database | Enter database credentials |
| 6 | Admin | Create the first administrator |
| 7 | Install | Writes `.env`, generates the app key, runs migrations, imports demo data, and creates the admin |
| 8 | Finish | Links to the admin panel and the site |

### Importing an existing database

If you already imported a database yourself (for example through cPanel), choose **I've already imported** on the Database step. The installer then skips migrations, only writes `.env`, and adds the administrator. You can also upload a `.sql` file directly.

### After installation

`storage/installed.lock` is created and prevents the installer from running again. Delete the `installer/` folder for extra safety.

---

## Updating

### Automatic update

1. Go to **Admin, Updates**.
2. Click **Check for Updates**.
3. When a new version appears, click **Install Update Now** and confirm.

A progress window shows each step in real time. Do not close the tab until it finishes. The page reloads when the update is complete.

| Step | What happens |
|---|---|
| Backup | Database dump and uploads are backed up |
| Download | The release ZIP is downloaded from GitHub through the safe downloader |
| Extract | The archive is inspected and extracted |
| Verify | The ZIP must contain `public/build/manifest.json` |
| Code snapshot | `app/`, `bootstrap/app.php`, `config/`, `routes/`, and `database/migrations/` are saved to a ZIP for rollback |
| Replace | Application files are replaced; protected folders are not touched |
| Migrate | `php artisan migrate --force` runs |
| Cleanup | Caches are cleared, update notifications are removed, and the site comes back online |

**Protected paths** (never overwritten): `.env`, `.env.backup`, `.env.example`, `storage`, `vendor`, `node_modules`, `.git`, `.github`, `.gitignore`, `public/uploads`, `public/storage`, `rj-content/themes`, `rj-content/plugins`, `installer`, `database/seeders/data`.

**Rollback:** if anything fails, the database is restored from the pre-update backup, files are restored from the code snapshot, maintenance mode is turned off, and the progress window shows the error.

Only one update can run at a time. A cache lock prevents concurrent updates.

### Update settings

On the Updates page:

- **GitHub Repository** (`update_repo`): the `owner/repo` that core updates are read from.
- **Automatic Update Checks** (`auto_check`): when enabled, RJ Nexus checks for core, theme, and plugin updates every 15 minutes and notifies admins through the notification bell.

You can also run a check from the command line:

```bash
php artisan rj:check-updates
```

### Updating from an older release

Older releases can show "Update prepared. Manual installation required". That message came from an early placeholder flow that never performed a real update. If you see it, upgrade once using the manual method below. After that, updates are automatic.

### Manual update

1. Back up your database and files.
2. Enable maintenance mode.
3. Download the latest release from GitHub.
4. Replace the files, keeping `.env`, `storage/`, `rj-content/themes/`, and `rj-content/plugins/`.
5. Run:

```bash
composer install --no-dev
php artisan migrate --force
php artisan optimize:clear
```

6. Disable maintenance mode.

With Git:

```bash
git pull origin main
composer install --no-dev
php artisan migrate --force
php artisan optimize:clear
```

---

## Themes

Themes live in `rj-content/themes/<folder>/` and are managed in **Appearance, Themes**. Themes you install are never touched by core updates.

### Folder structure

```
my-theme/
  theme.json            required manifest
  screenshot.png        preview image
  views/
    layout.blade.php
    home.blade.php
    archive.blade.php
    single-post.blade.php
    single-page.blade.php
    templates/          custom page templates
    partials/
    errors/             optional error pages
  assets/               CSS, JS, images, video served by the theme
  demo/data/            optional demo content (JSON)
  src/                  optional PHP classes (provider, widgets, services)
```

Theme views are available under the `theme::` namespace.

### theme.json

Only `name` is strictly required. If `slug` is missing, it is generated from the name.

```json
{
    "name": "My Theme",
    "slug": "my-theme",
    "version": "1.0.0",
    "author": "Your Name",
    "author_url": "https://github.com/your-name",
    "repo": "your-name/my-theme",
    "description": "Short description.",
    "license": "MIT",
    "logo": "https://example.com/screenshot.png",
    "requires": { "rj_cms": ">=1.0.0", "php": ">=8.2" },
    "supports": {
        "builder_header": true,
        "builder_footer": true,
        "builder_page": true,
        "builder_popup": true,
        "custom_logo": true,
        "custom_colors": true,
        "custom_fonts": true,
        "post_thumbnail": true,
        "post_excerpt": true,
        "menus": ["header", "footer", "mobile"]
    },
    "views": {
        "layout": "views/layout.blade.php",
        "single_post": "views/single-post.blade.php",
        "single_page": "views/single-page.blade.php",
        "archive": "views/archive.blade.php"
    },
    "custom_templates": [
        {
            "id": "landing",
            "label": "Landing Page",
            "description": "Full-width hero with centered CTA.",
            "view": "views/templates/landing.blade.php",
            "icon": "rocket"
        }
    ],
    "customizer": { "sections": {} }
}
```

| Key | Purpose |
|---|---|
| `repo` | GitHub `owner/repo` used to check for theme updates |
| `update_url` | Alternative to `repo`: a URL returning JSON with `version` and `download_url` |
| `parent` | Slug of a parent theme; makes this theme a child theme |
| `namespace` and `provider` | PHP namespace and service provider class loaded from `src/` |
| `preview`, `screenshot`, `logo` | Image used in the theme list, checked in this order |
| `custom_templates` | Page templates that editors can choose for a page |

### Customizer

The `customizer` key describes the controls shown in the theme customizer. Each section has a `label`, an `icon`, and a list of `controls`.

```json
"customizer": {
    "sections": {
        "colors": {
            "label": "Colors",
            "icon": "palette",
            "controls": {
                "primary_color": { "type": "color", "label": "Primary Color", "default": "#7c3aed" }
            }
        }
    }
}
```

Supported control types: `color`, `text`, `textarea`, `url`, `select` (with `options`), `range` (with `min`, `max`, `step`, optional `suffix`), and `toggle`.

### Child themes

Add `"parent": "parent-slug"` to the child's `theme.json`. The child's views take priority, and any view it does not define falls back to the parent. The parent theme must be installed, otherwise the child cannot be activated.

### Custom PHP code

If `theme.json` declares `namespace` and `provider`, classes inside the theme's `src/` folder are autoloaded and the provider is registered when the theme is active.

### Custom error pages

A theme can provide its own error pages. RJ Nexus checks `theme::errors.<code>` (for example `errors/404.blade.php`) before falling back to the system pages.

### Demo content

To export the current site content into the active theme so users can import it after installation:

```bash
php artisan rj:export-theme-demo
```

The files are written to the theme's `demo/data/` folder as JSON.

### Installing, activating, deleting

- **Install:** upload a ZIP in Appearance, Themes, or install from the registry (Browse). The ZIP is inspected before extraction.
- **Activate:** the theme folder must exist, and a child theme needs its parent.
- **Delete:** you cannot delete the active theme or the default `rj-default` theme.

### Theme updates

Themes with `repo` are checked against that repository's latest GitHub release. The release's `.zip` asset is preferred; otherwise the source zipball is used. An **update available** badge appears on the theme. During an update the old folder is moved to a `.bak` location and restored automatically if the new files cannot be moved. Metadata such as `repo`, `customizer`, and `origin_domain` is preserved.

---

## Plugins

Plugins live in `rj-content/plugins/<folder>/` and are managed in **Plugins**.

### Folder structure

```
my-plugin/
  plugin.json           required manifest
  src/
    Plugin.php          main file
    MyPluginServiceProvider.php
    Controllers/
    Models/
    Migrations/
    Widgets/
  routes/
    admin.php
    frontend.php
  views/
  assets/
  README.md
  LICENSE
```

### plugin.json

`name` and `main` are required.

```json
{
    "name": "Form Builder",
    "slug": "form-builder",
    "version": "1.0.0",
    "author": "Author Name",
    "author_url": "https://github.com/author",
    "plugin_url": "https://github.com/author/rj-plugin-form-builder",
    "description": "Create, manage, and embed forms.",
    "license": "MIT",
    "main": "src/Plugin.php",
    "namespace": "RjPlugins\\FormBuilder",
    "provider": "RjPlugins\\FormBuilder\\FormBuilderServiceProvider",
    "requires": { "rj_cms": ">=1.0.0", "php": ">=8.2" },
    "provides": {
        "admin_menu": [
            {
                "id": "forms",
                "title": "Forms",
                "icon": "clipboard-list",
                "route": "admin.plugin.forms.index",
                "position": 30
            }
        ],
        "widgets": ["RjPlugins\\FormBuilder\\Widgets\\FormWidget"],
        "routes": { "admin": "routes/admin.php", "frontend": "routes/frontend.php" },
        "views": "views",
        "migrations": "src/Migrations",
        "assets": "assets"
    },
    "update_url": "https://raw.githubusercontent.com/author/rj-plugin-form-builder/main/plugin.json"
}
```

| Key | Purpose |
|---|---|
| `main` | Entry file, loaded when no service provider is used |
| `namespace` | PSR-4 style namespace mapped to the plugin's `src/` folder |
| `provider` | Service provider class; it should extend `App\Plugins\PluginServiceProvider` |
| `plugin_url` | GitHub repository URL; used to check for plugin updates |
| `provides.admin_menu` | Sidebar menu entries |
| `provides.widgets` | Widget classes registered into RJBuilder |
| `provides.routes` | Route files for the admin area and the frontend |
| `provides.migrations` | Migration folder (default `database/migrations`) |
| `provides.assets` | Public assets folder (default `assets`) |

Plugins and themes are fully isolated, each with its own routes, views, and migrations.

### Activation lifecycle

- **Activate:** the main file must exist and the `requires` conditions must be met. Plugin migrations run automatically, and the widget registry and caches are refreshed. A plugin that throws an error is marked with an error status.
- **Deactivate:** if the manifest's `class` has a static `deactivate` method, it is called.
- **Delete:** deactivate the plugin first. Active plugins cannot be deleted.

### Adding widgets to RJBuilder

RJBuilder (80+ ready-made widgets, drag-and-drop, responsive controls, dynamic tags) is maintained by the RJ Nexus team. Additional widgets are delivered as plugins: list your widget classes under `provides.widgets` in `plugin.json`. Form Builder is the reference example.

### Plugin updates

Plugins are checked through the GitHub repository in `plugin_url`. The release's `.zip` asset is preferred, and the prerelease flag is recorded. For private repositories or higher rate limits, add a GitHub token in the options (`github_token`). Updates use the same `.bak` rollback as themes, and the plugin's own migrations run after an update.

---

## Publishing to the Registry

The registry is the list behind **Appearance, Themes, Browse** and **Plugins, Browse**. Anything merged into [rj-registration](https://github.com/rj-nexus/rj-registration) becomes available to every RJ Nexus installation on its next registry refresh.

### Submit through the web form (recommended)

1. Open the [submission form](https://rj-nexus.github.io/rj-registration/) and fill in the fields.
2. Click **Continue on GitHub**. A prefilled issue opens.
3. Click **Submit new issue**.
4. A bot validates the submission and opens a Pull Request for you. No fork and no JSON editing is needed.

### Submit through a manual Pull Request

1. Fork the registry repository.
2. Add your entry to `themes.json` or `plugins.json`, following the schema in `schema/`.
3. Update `count` and `updated_at` in `registry.json`.
4. Open a Pull Request. CI validates the schema, duplicates, and your repository manifest.

### Entry requirements

| Requirement | Details |
|---|---|
| Repository | Must be public on GitHub |
| Manifest | `theme.json` or `plugin.json` at the repository root |
| Manifest fields | Valid `name` and `version` |
| Name match | The manifest `name` must match the registry entry `name` |
| Images | Logos and screenshots must be direct `https://` URLs |
| Tags | Lowercase, hyphen-separated, at most 8 |
| Category | Must be a value from the schema's allowed list |

Free image hosts that work without an account: freeimage.host, imgbb.com, postimages.org, and mini-tools.uk. Any direct HTTPS URL also works.

### Review process

The bot creates the Pull Request with `verified: false` and `featured: false`. CI checks it again, and maintainers review and merge it. The `verified` and `featured` flags are set by maintainers after review.

Full rules and examples are in the registry's [CONTRIBUTING.md](https://github.com/rj-nexus/rj-registration/blob/main/CONTRIBUTING.md).

---

## Caching

RJ Nexus ships with a built-in, two-layer page caching system, so the site stays fast under real traffic, even on modest shared hosting.

| | Response Cache | LiteSpeed LSCache |
|---|---|---|
| Package | `laravel-responsecache` | `litespeed/lscache-laravel` |
| Cache level | Application (Laravel) | Web server (LiteSpeed) |
| Hosting requirement | Any PHP hosting | LiteSpeed or OpenLiteSpeed |
| How it works | Complete application responses are stored and served directly on repeat requests, skipping most of the framework work | Pages are cached at the web server level and delivered before PHP is even started |
| Best for | Universal baseline speed-up | Maximum speed on LiteSpeed hosts |

Cache behavior is managed from **Admin, Settings, Cache**.

Other performance features: WebP image optimization, lazy loading, and fast asset compilation with Vite.

---

## Security

### Account and access

- Two-factor authentication and email verification
- Rate limiting on sensitive routes
- Role-based access control with fine-grained permissions for every admin section
- Activity log for post, media, user, template, category, tag, menu, and role changes, plus login and logout events. Entries can be deleted from the log. Posts and pages also keep revisions
- Security headers (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`) and optional forced HTTPS through middleware

### Files and media

- Custom `.htaccess` files in the root and in `public/` block direct access to `.env`, `vendor/`, `app/`, `storage/`, and similar paths
- Uploads use a whitelist of safe file types; PHP, executables, and scripts are rejected
- Images are converted to WebP, limited to 1920 px width, at quality 85

### Update and download protection

All core, theme, and plugin downloads go through a dedicated safe downloader and archive inspector.

| Protection | What it does |
|---|---|
| Scheme check | Only `http` and `https` are allowed; `file://`, `php://`, `gopher://`, `dict://`, and `ftp://` are blocked |
| SSRF protection | URLs that resolve to localhost, private ranges (`10.x`, `172.16.x`, `192.168.x`), link-local and cloud metadata (`169.254.x`), or private IPv6 ranges are rejected |
| Redirect rules | At most 5 redirects, only to `http` or `https`, and every redirect is checked again |
| Size limit | Downloads are limited to 50 MB by default |
| Origin domain lock | A theme or plugin remembers where it was installed from and accepts updates only from the same origin. GitHub hosts (`github.com`, `codeload.github.com`, `objects.githubusercontent.com`, and related) count as one origin. Older installs adopt their origin on the next successful update |
| ZIP Slip and ZIP bomb protection | Archives with absolute paths, `../` traversal, Windows drive letters, or symlinks are blocked, as are archives over 500 MB uncompressed or with more than 10,000 files |
| Metadata preservation | Update source fields cannot be overwritten by a downloaded manifest |
| Slug hijack protection | A new folder cannot take over a theme or plugin whose original folder still exists |
| `.bak` rollback | Theme and plugin folders are restored automatically if an update fails |

### Debugging

With `APP_DEBUG=true`, a 500 error shows a detailed debug page with the stack trace and request data. Keep debug mode off on production sites.

---

## Multi-language

- 55 languages are supported, and language files are included in `lang/`. Choose the active frontend languages in **Settings, Language**.
- Every language has its own URL, for example `/en/about` and `/az/haqqimizda`.
- Posts, pages, categories, and tags have translation tables, and each language has its own URL slug.
- If a field is empty in a translation, it is filled automatically from the base language. If the base slug changes, a translation slug that was not edited manually follows it.
- The frontend language switcher redirects to the translated slug of the current page.
- Right-to-left languages such as Arabic, Hebrew, Persian, Urdu, and Kurdish automatically get `dir="rtl"`.
- All interface text is wrapped in `__()` so it can be translated.

### Supported languages

| Language | Code | Language | Code | Language | Code |
|---|---|---|---|---|---|
| Amharic | `am` | Hungarian | `hu` | Quechua | `qu` |
| Arabic | `ar` | Indonesian | `id` | Romanian | `ro` |
| Armenian | `hy` | Italian | `it` | Russian | `ru` |
| Azerbaijani | `az` | Japanese | `ja` | Serbian | `sr` |
| Bengali | `bn` | Kazakh | `kk` | Spanish | `es` |
| Bulgarian | `bg` | Kinyarwanda | `rw` | Swahili | `sw` |
| Chinese (Simplified) | `zh` | Korean | `ko` | Swedish | `sv` |
| Chinese (Traditional) | `zh_TW` | Kurdish | `ku` | Tagalog | `tl` |
| Czech | `cs` | Kyrgyz | `ky` | Tamil | `ta` |
| Danish | `da` | Malay | `ms` | Telugu | `te` |
| Dutch | `nl` | Maori | `mi` | Thai | `th` |
| English | `en` | Marathi | `mr` | Turkish | `tr` |
| Estonian | `et` | Norwegian | `no` | Ukrainian | `uk` |
| Finnish | `fi` | Persian | `fa` | Urdu | `ur` |
| French | `fr` | Polish | `pl` | Uzbek | `uz` |
| Georgian | `ka` | Portuguese | `pt` | Vietnamese | `vi` |
| German | `de` | Portuguese (Brazil) | `pt_BR` | | |
| Greek | `el` | Haitian Creole | `ht` | | |
| Hausa | `ha` | Hebrew | `he` | | |
| Hindi | `hi` | | | | |

---

## AI features

| Feature | Provider | Key needed |
|---|---|---|
| Dashboard assistant, Ctrl+K search, support | Free AI bridge (Groq, Mistral, Pollinations, LLM7 through a proxy) | No |
| Content generation, SEO generation and audits, code assistance, translation | OpenRouter | Yes, your own key in **Settings, AI** |

Bulk translation preserves HTML. The dashboard assistant searches the Markdown files in `resources/docs/` to answer questions, can read live statistics such as post counts, and switches to another provider automatically if one fails. If none respond, Ctrl+K falls back to a local menu search.

---

## Admin tools

### Marketing Post Generator

A built-in design studio that turns your posts into ready-to-share graphics. Open it with the **Create Marketing Post** button on the Posts page.

- Pick one of your posts and design a social media graphic without leaving the admin panel
- Choose from 8 layouts and 8 quick styles
- Set your own gradients or image, and add your logo and brand
- Export as PNG, JPG, or WebP
- Download every social format (1:1, 4:5, 9:16, 16:9, 4:3) in one ZIP
- Copy the image to the clipboard, or save the design as a reusable template

### Quick Edit

Change the title, the slug, and the status of a post or page straight from the list, without opening the full editor. For example, move a published post back to draft in one step.

### Notifications

Browser notifications alert admins the moment a new notification arrives, even when the admin tab is in the background. More than 20 notification sounds are available, and site cards show an indicator when new notifications come in.

### Other tools

- **AI Global Search** (Ctrl+K) across the admin panel
- **RJ Apps** section in the sidebar
- **Media Library** with automatic WebP conversion
- **KYC Management**
- **Tools, Backup** for database and file backups
- **Settings**: AI, Colors, Cache, Language, Notifications, Updates

---

## Live demo

You can try RJ Nexus on the demo site. It may not run the latest release; it only shows how RJ Nexus looks and works.

| | |
|---|---|
| Demo site | [rj-nexus.onrender.com](https://rj-nexus.onrender.com) |
| Admin panel | [rj-nexus.onrender.com/admin](https://rj-nexus.onrender.com/admin) |
| Email | `admin@admin.com` |
| Password | `admin123` |

---

## Troubleshooting

| Problem | Solution |
|---|---|
| "Manual installation required" on the Updates page | You are on an older release without the automatic updater. Upgrade once manually, see [Updating from an older release](#updating-from-an-older-release) |
| Update fails and the site rolls back | Read the error in the progress window and check `storage/logs/laravel.log`. The database and files are already restored |
| "manifest.json" error during update | The release ZIP must contain `public/build/manifest.json` and its files must be at the ZIP root |
| Update says another update is running | An update lock lasts up to 15 minutes. Wait and try again |
| Site stuck in maintenance mode | Run `php artisan up` |
| Theme or plugin shows no update badge | Check that `repo` (themes) or `plugin_url` (plugins) is set in the manifest, then press **Check for Updates** |
| Update blocked: domain mismatch | The download URL is on a different domain than the original install. This is intentional protection |
| Installer shows a failed requirement | Fix the PHP version, extension, or folder permission, then press **Check** |
| Installer opens again after install | Make sure `storage/installed.lock` exists and delete the `installer/` folder |
| Pages do not reflect changes | Clear the cache in **Settings, Cache**, or run `php artisan optimize:clear` |

Report bugs on [GitHub Issues](https://github.com/rj-nexus/rj-nexus/issues). For questions, suggestions, and complaints, use [GitHub Discussions](https://github.com/orgs/rj-nexus/discussions).

---

## Contributing and releases

### Reporting issues

Use [GitHub Issues](https://github.com/rj-nexus/rj-nexus/issues). Include your RJ Nexus version, PHP version, hosting type, and the relevant part of `storage/logs/laravel.log`.

### Contributing code

Bug reports, feature ideas, and pull requests are welcome. Open an issue before starting work on a large change, fork the repository, create a feature branch, follow PSR-12, and open a pull request with a clear description.

### Preparing a release ZIP

Before publishing a release:

- Run `npm run build` so that `public/build/manifest.json` exists
- Exclude `.env`, `storage/`, `public/uploads/`, `rj-content/themes/`, and `rj-content/plugins/`
- Exclude `bootstrap/cache/*` (keep only `.gitignore`)
- Exclude `vendor/`, or include it only if the PHP version matches the target
- Keep the `installer/` folder in the ZIP
- Put the files at the ZIP root, with no wrapper folder
- Use a stable (non-prerelease) GitHub release; the updater skips prereleases
- Write release notes with `Added`, `Changed`, `Fixed`, and `Security` headings. The admin panel shows them as a clean grouped list

### Conventions

- Tables, functions, routes, and constants use the `rj_` prefix
- All UI text uses `__()`
- No emoji in the interface; icons are SVG
- Commit messages follow `feat(...)`, `fix(...)`, `perf(...)`, `docs(...)`, `chore(...)`, `refactor(...)`

---

Created by Ruhid Javadov. Released under the MIT License.