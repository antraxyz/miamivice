# Miami Vice theme for phpMyAdmin

A dark, neon-inspired theme for phpMyAdmin 5.2.

## Installation

1. Copy this directory to `themes/miamivice/` inside your phpMyAdmin installation.
2. Enable the theme manager in `config.inc.php`:

```php
$cfg['ThemeManager'] = true;
$cfg['ThemeDefault'] = 'miamivice';
```

## Structure

- `css/` - compiled stylesheets (`theme.css`, `theme.rtl.css`)
- `scss/` - SCSS sources; `theme.scss` is the entry point
- `img/` - theme icons and images
- `jquery/` - jQuery UI styles and images
- `theme.json` - theme metadata
- `screen.png` - theme preview

## Development

Compile `scss/theme.scss` with a Sass compiler that resolves the Bootstrap 5 SCSS sources, and write the output to `css/theme.css` and `css/theme.rtl.css`.

## License

This theme is licensed under the GNU General Public License v2.0 only (`GPL-2.0-only`). See the `LICENSE` file for the full text.
