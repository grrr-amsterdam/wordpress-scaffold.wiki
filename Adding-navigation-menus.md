### Adding a menu location

- Go to `Grrr\Theme\Setup`
- Add a menu location to `NAV_MENUS`

### Adding the menu to your template

Include a menu partial and pass the menu location as argument. By default the `partials/menu.twig` is used. Example:

```twig
{% include 'partials/menu.twig' with { 'menu': menus.primary_navigation } only %}
```

If you'd like, you could create individual partials for each menu.

### Editing menu contents

- Go to the WordPress CMS: `Appearance › Menus`
- Create a new menu and link it to the newly created location
- Add some items