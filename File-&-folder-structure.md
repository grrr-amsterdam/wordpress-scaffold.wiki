We're using a some naming conventions for certain types of templates. Some are based on WordPress conventions, some are invented by ourselves.

### Template types

- `Archive`: an index page for a post type
- `Block`: a page block, mostly used by ACF flexible content
- `Flex`: a wrapper for blocks, used by ACF flexible content
- `Partial`: anything small and not falling into any of the other categories
- `Preview`: used to display a preview version of the post type
- `Single`: a detail page for a post type
- `Template`: a page template (chosen in the `Page Attributes` metabox)

### Template folder & filenames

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

---

See also:

- [WordPress template hierarchy](WordPress-template-hierarchy)
- [Rendering the right Twig template](Rendering-the-right-Twig-template)