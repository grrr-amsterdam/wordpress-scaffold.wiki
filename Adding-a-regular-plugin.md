Public plugins found on WordPress.org are required by [Composer](https://getcomposer.org/). These are fetched from [WordPress Packagist](https://wpackagist.org/), and will be installed in the `web/app/plugins/` directory.

### Adding a plugin

To require a plugin, run:

```sh
$ composer require wpackagist-plugin/<plugin-slug>
```

### Finding a plugin

There are two methods to find plugins: 

- You can [search](https://wpackagist.org/) for the plugin on WordPress Packagist
- You can extract the slug from the plugin site on [wordpress.org](https://wordpress.org/plugins/): `https://wordpress.org/plugins/<plugin-slug>/`
