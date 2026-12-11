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

The stylesheets are built from `scss/theme.scss` using Bootstrap 5.2.3 SCSS sources, which must be resolvable by the Sass compiler (for example, install `bootstrap@5.2.3` and pass its `node_modules` directory as a load path to `sass`).

```sh
npm install sass@1.109.0 bootstrap@5.2.3 rtlcss@4.4.0
npx sass --no-source-map --load-path=node_modules scss/theme.scss css/theme.css
npx rtlcss css/theme.css css/theme.rtl.css
```

`css/theme.rtl.css` is generated from `css/theme.css` with `rtlcss`, so regenerate both files after changing any SCSS.

## License

This theme is licensed under the GNU General Public License v2.0 only (`GPL-2.0-only`). See the `LICENSE` file for the full text.

## Icons

The icons in `img/bi/` are from [Bootstrap Icons](https://icons.getbootstrap.com/), licensed under the MIT License (Copyright (c) 2019-2024 The Bootstrap Authors).
