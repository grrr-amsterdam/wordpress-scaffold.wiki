WordPress has a [template hierarchy](https://developer.wordpress.org/themes/basics/template-hierarchy/), which means it will automatically look up templates based on which page is requested. 

Example: if you're requesting the configured front page, it will first look for a `front-page.php` file. If it's not there, it will fall back to templates lower in the hierarchy. 

See the [visual overview](https://wphierarchy.com/) to get a better impression.

### Twig file & folder structure

We're using a few naming conventions for certain types of templates (mostly based on WordPress conventions):

- `Archive`: an index page for a post type
- `Block`: a page block, mostly used by ACF flexible content
- `Flex`: a wrapper for blocks, used by ACF flexible content
- `Preview`: used to display a preview version of the post type
- `Single`: a detail page for a post type
- `Template`: a page template (chosen in the `Page Attributes` metabox)

We're prefixing specific templates, meaning all templates for specific post type start with that types name (eg. `example-single`, `example-archive`, etc..). 

Furthermore, we're putting all specific templates in folders. Having the name in the file itself makes it more clear what the template is while working on it, and having folders keeps everything clean and tidy.

```sh
templates/archives/<name>-archive.twig
templates/blocks/<name>-block.twig
templates/flex/<name>-flex.twig
templates/singles/<name>-single.twig
templates/partials/*.twig 
templates/previews/<name>-preview.twig
templates/templates/<name>-template.twig
```

### Rendering the right Twig template

Since we're using Twig templates, we'll need to instruct WordPress to look for the right Twig templates. This means we're still using the template lookup systems used by WordPress. In those PHP files, we guide WordPress to the templates we want.

Here's an example of `single.php`. This will first check if there's a specific template for the requested post type, and then fall back to `single.twig` if there isn't:

```php
$context = Timber::get_context();
$context['templates'] = [
    'single-' . $post->post_name . '.twig',
    'single.twig',
];;
Timber::render('base.twig', $context);
```

### Adding a post type template

If you want to create a template for a post type called `example`, you could:

- Create a single template: `templates/singles/example-single.twig`
- Create an archive template: `templates/singles/example-archive.twig`

This will automatically render these templates for that specific post type.

### Adding a page template

To create a page template which you can choose in the 'Page Attributes' metabox:

- Create a page template file ([example](https://github.com/grrr-amsterdam/wordpress-scaffold/blob/master/web/app/themes/wordpress-scaffold/template-example.php))
- Create a Twig template which is called by the page template file ([example](https://github.com/grrr-amsterdam/wordpress-scaffold/blob/master/web/app/themes/wordpress-scaffold/templates/templates/example-template.twig))