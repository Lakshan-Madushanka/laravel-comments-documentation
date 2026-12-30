---
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# 🌈 Themes

Package provides 4 themes currently.

* default - classic theme
* github - github style
* modern - Elegant interfaces designed to align with modern aesthetics.
* fancy - Modern themed interface with an enhanced thread layout and participants.

You can change the theme using `theme` key in the config file.

```php
// config/commenter.php

return [
    /**
     * Available themes default, github, modern, fancy
     */
    'theme' => 'default',
];
```

## Theme files in v4

In v4, every theme is defined in its own PHP file under `resources/themes`. A theme file returns a flat array of named visual parts mapped to Tailwind CSS class strings.

The package ships these definitions:

```
resources/themes
    |-- default.php
    |-- github.php
    |-- modern.php
    |-- fancy.php
```

For example, a theme file looks like this:

```php
<?php

// resources/themes/modern.php

return [
    'item.frame' => 'flex gap-x-2 sm:gap-x-4 pb-2 text-(--commenter-secondary) bg-(--commenter-bg-secondary) dark:bg-black! dark:text-white! border rounded-lg p-4',
    'item.avatar.image' => 'h-10 w-10 sm:h-12 sm:w-12 rounded-full border border-gray-200',
    'comments.new.wrapper' => 'text-(--commenter-primary)',
    'reactions.reaction' => 'cursor-pointer rounded-sm px-1 hover:bg-(--commenter-hover)! bg-(--commenter-bg-primary) rounded-lg dark:bg-slate-900! dark:hover:bg-slate-600!',
    // ... other visual parts
];
```

Views never check the theme name directly. Instead, they ask the theme object for the classes of a named part:

```blade
<div @class($theme->get('item.frame'))>
    ...
</div>
```

Some optional visual parts are controlled by whether a key has a value:

```blade
@if ($theme->has('participants.root'))
    <div @class($theme->get('participants.root'))>
        ...
    </div>
@endif
```

Because of this, changing a theme file changes only that visual part across the whole Commenter UI. You don't need to publish or edit Blade views to restyle Commenter.

### Override a built-in theme

To override styles for an existing theme, publish its definition file using the Artisan command:

```bash
php artisan commenter:publish-theme modern
```

This copies the theme file to:

```
resources/themes/commenter/modern.php
```

You can also run the command interactively to choose a theme, publish all bundled themes, or overwrite existing published theme files:

```bash
# Choose a theme interactively
php artisan commenter:publish-theme

# Publish all bundled themes
php artisan commenter:publish-theme --all

# Overwrite an existing published theme file
php artisan commenter:publish-theme modern --force
```

Alternatively, you can publish all bundled themes with Laravel's `vendor:publish` command:

```bash
php artisan vendor:publish --tag=commenter-themes
```

Then edit the class strings you want to change:

```php
<?php

// resources/themes/commenter/modern.php
// Keep the complete set of keys from the package file and edit only the values you need.

return [
    // ... unchanged keys copied from the package theme

    'item.frame' => 'flex gap-x-4 rounded-2xl border border-slate-200 bg-white p-5 dark:border-slate-700 dark:bg-slate-900',
    'item.avatar.image' => 'h-12 w-12 rounded-full border border-slate-200 object-cover',
    'comments.new.wrapper' => 'inline-flex items-center rounded-lg bg-emerald-600 text-white hover:bg-emerald-700',
    'comments.new.link' => 'inline-flex items-center gap-1.5 px-3 py-2 text-sm font-semibold text-white',
];
```

Keep `'theme' => 'modern'` in `config/commenter.php`. Commenter checks `resources/themes/commenter/modern.php` before the package file and automatically uses your override.

{% hint style="warning" %}
A theme file is used as-is; it is not merged with the package theme. Missing keys resolve to an empty string, which removes those classes and can hide optional visual parts. Always start from the complete package theme file and keep all keys intact.
{% endhint %}

You can also place the override at `resources/themes/{theme}.php` (for example, `resources/themes/modern.php`). Resolution order is:

1. A path configured in `commenter.theme_paths.{theme}`, if present.
2. `resources/themes/commenter/{theme}.php`
3. `resources/themes/{theme}.php`
4. The theme file bundled with the package.

If no matching theme file is found, Commenter falls back to the `default` theme.

### Create a custom theme

You can create a completely new theme by publishing a built-in theme (for example, `php artisan commenter:publish-theme modern`) and renaming the file:

```
resources/themes/commenter/mytheme.php
```

Then update `config/commenter.php`:

```php
// config/commenter.php

return [
    'theme' => 'mytheme',
];
```

You only need to change the keys you want to customize. For example, you can change colors, borders, spacing, typography, reaction styles, and thread layout by updating the corresponding class strings in `mytheme.php`.

If you want to store theme files somewhere else, map the theme name to a path in the config file:

```php
// config/commenter.php

return [
    'theme' => 'mytheme',

    'theme_paths' => [
        'mytheme' => resource_path('themes/custom/mytheme.php'),
    ],
];
```

### Empty values and optional parts

Theme values are plain class strings, and an empty string has a meaning:

* `'item.divider' => ''` — omits the divider classes.
* `'participants.root' => ''` — disables the participants area (the view checks `$theme->has('participants.root')`).
* `'item.thread.root' => ''` — uses the standard comment layout instead of the threaded/curved layout.
* `'reaction.show.active' => ''` — disables the extra active-state classes for reaction buttons.

Some keys are grouped by visual part. Common key prefixes include:

| Prefix | Controls |
| --- | --- |
| `comments.*` | Comment list header, filters, create button, empty/end states |
| `replies.*` | Reply list, filters, indentation, thread wrappers, empty/end states |
| `item.*` | Comment item frame, avatar, header, meta, menu, text, dividers, reply count |
| `reply.item.*` | Reply item layout, header, menu, text, and nested reply list |
| `reactions.*` / `reaction.*` | Reaction buttons, active states, counts, reaction popover |
| `form.*` | Comment and reply create/update form wrappers |
| `app.*` / `editor.frame` | Main app frame, surface, divider, and editor wrapper |
| `button.*` / `chip.*` / `input.class` / `dropdown.*` / `link.class` | Shared UI components |
| `icon.*` / `pencil.*` | Icon sizing and pencil stroke styling |
| `participants.root` | Participants area visibility and layout |

### Tailwind classes and assets

Theme files contain Tailwind utility classes, so those classes must be present in the compiled CSS.

* If you use the prebuilt assets via `@commenterStyles`, classes already compiled into the package CSS work immediately.
* If you add new Tailwind utility classes in your theme file, make sure Tailwind scans your theme file and rebuild your stylesheet. Add the theme directory to the `content` array in your `tailwind.config.js`:

```javascript
// tailwind.config.js

export default {
    content: [
        './resources/**/*.blade.php',
        './resources/themes/**/*.php',
    ],
    // ...
};
```

See the [customization guide](../advance/customization.md) for the full asset-building setup.

The existing color configuration continues to work with theme files. Built-in themes use CSS variables such as `bg-(--commenter-primary)` and `text-(--commenter-primary)`, so changing keys like `primary_color` in `config/commenter.php` updates colors without editing theme files.

### Changing Colors

Most of the time, all you need is to adjust the colors of your commenting system to match your site's design. You can easily do this by updating the relevant keys in the configuration files. For more detailed layout or component styling overrides, use a theme file as described above. For advanced configurations, please refer to the [customization section](../advance/customization.md).

<figure><img src="../.gitbook/assets/Screenshot 2024-12-20 095512.jpg" alt=""><figcaption></figcaption></figure>

```php
// comments.php

return [
    'theme' => 'modern',

    'primary_color' => '#000000',

    'secondary_color' => '#000000',

    'bg_primary_color' => '#ededed',

    'bg_secondary_color' => 'white',

    'active_color' => 'rgb(209,213,219)',

    'hover_color' => 'rgb(229,231,235)',

    'button_color' => '#0000FF',

    'button_hover_color' => '#0707a5',

]
```

### Default

<figure><img src="../.gitbook/assets/default_style.png" alt=""><figcaption></figcaption></figure>

### GitHub

<figure><img src="../.gitbook/assets/github_style.png" alt=""><figcaption></figcaption></figure>

### Modern

<figure><img src="../.gitbook/assets/Screenshot 2024-12-20 155943.png" alt=""><figcaption></figcaption></figure>
