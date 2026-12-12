# Gitvise

WordPress PHP library for plugin updates from **GitHub releases**: uses the latest release tag as the version and the release ZIP as the package.

[![Latest version](https://img.shields.io/packagist/v/ernilambar/gitvise?style=flat&logo=packagist&label=version&color=007ec6)](https://packagist.org/packages/ernilambar/gitvise)
[![CI](https://img.shields.io/github/actions/workflow/status/ernilambar/gitvise/test.yml?branch=main&style=flat&logo=github&label=CI)](https://github.com/ernilambar/gitvise/actions/workflows/test.yml)
[![PHP 7.4 or later](https://img.shields.io/packagist/php-v/ernilambar/gitvise?style=flat&logo=php&logoColor=white&label=PHP&color=777BB4)](composer.json)
[![WordPress 6.0 or later](https://img.shields.io/badge/WordPress-6.0%2B-21759B?style=flat&logo=wordpress&logoColor=white)](https://wordpress.org/)
[![License](https://img.shields.io/github/license/ernilambar/gitvise?style=flat&label=License&color=007ec6)](LICENSE)

**Requirements:** PHP 7.4+, WordPress 6.0+

---

## Installation

```bash
composer require ernilambar/gitvise
```

In your plugin, load the library via its entry point:

```php
require_once __DIR__ . '/vendor/ernilambar/gitvise/init.php';
```

---

## Usage

```php
use Nilambar\Gitvise\Updater;

$updater = new Updater( 'your-github-user/your-repo-name', __FILE__ );
$updater->init();
```

**Optional:** Third argument = custom update slug (when plugin dir name differs from desired slug). Fourth argument = GitHub personal access token (for higher API rate limit).

```php
$updater = new Updater( 'user/repo', __FILE__, 'repo-slug', 'ghp_your_token' );
$updater->init();
```

---

## How it works

On each update check, the library fetches the latest release from the GitHub API, compares the tag (e.g. `v1.2.3` → `1.2.3`) with the installed version from WordPress’s transient, and populates the update with a ZIP asset from the release. The `plugins_api` filter is handled so “View details” shows release info.

---

## License

[MIT](LICENSE)
