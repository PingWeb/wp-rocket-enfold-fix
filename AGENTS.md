# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This repository contains a single-file WordPress plugin (`wp-rocket-enfold-fix/wp-rocket-enfold-fix.php`) that disables WP Rocket's LazyLoad on pages containing Enfold masonry shortcodes (`av_masonry_gallery`, `av_masonry_entries`). There are no dependencies, no build system, and no automated tests.

### Development Environment

The dev environment requires:
- **PHP 8.x** with extensions: `php-mysql`, `php-xml`, `php-mbstring`, `php-curl`
- **MariaDB** (or MySQL) running locally
- **WordPress** installed in `/var/www/html` with a database named `wordpress`
- **WP-CLI** at `/usr/local/bin/wp` for command-line WordPress management

### Running the Application

1. Start MariaDB: `sudo mariadbd-safe &`
2. Start the PHP dev server: `cd /var/www/html && php -S 0.0.0.0:8080 -t /var/www/html &`
3. Access WordPress at `http://localhost:8080` (admin: `admin` / `admin`)

The plugin is symlinked from `/workspace/wp-rocket-enfold-fix` into `/var/www/html/wp-content/plugins/wp-rocket-enfold-fix`.

### Lint / Validation

- PHP syntax check: `php -l wp-rocket-enfold-fix/wp-rocket-enfold-fix.php`

### Testing the Plugin Logic

Since there are no automated tests, use WP-CLI `wp eval` to test the plugin's behavior. The shortcodes must be registered first (Enfold theme is not installed) before `has_shortcode()` will detect them. Example:

```bash
wp eval '
add_shortcode("av_masonry_gallery", function() { return ""; });
global $post;
$post = get_post(<PAGE_ID_WITH_MASONRY_SHORTCODE>);
setup_postdata($post);
if(has_shortcode($post->post_content, "av_masonry_gallery")) {
    add_filter("do_rocket_lazyload", "__return_false");
    echo "LazyLoad disabled: " . var_export(apply_filters("do_rocket_lazyload", true), true);
}
' --path=/var/www/html --allow-root
```

### Gotchas

- `has_shortcode()` requires the shortcode to be registered via `add_shortcode()`. Since the Enfold theme is not installed, you must register `av_masonry_gallery` and `av_masonry_entries` as dummy shortcodes before testing.
- The PHP built-in dev server does not support `.htaccess` rewrites. WordPress permalink settings should be set to "Plain" when using it.
- MariaDB uses unix socket auth for root by default; the WordPress config uses a `wpuser`/`wppass` credential pair.
