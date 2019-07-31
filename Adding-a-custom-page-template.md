Sometimes you need a specific template for regular pages. In that you can use _custom page templates_, which can be chosen in the 'Page Attributes' metabox on any page and post types that support it.

Here's how you create it:

### 1. Create a custom template file

- Create a custom page template file called `template-<name>.php` ([example](https://github.com/grrr-amsterdam/wordpress-scaffold/blob/master/web/app/themes/wordpress-scaffold/template-example.php))
- Make sure the name of the template is in the PHP comment in top of the file

Note that changing the name of the template removes it from any linked page and ACF groups.

### 2. Create a Twig template

- Create a Twig template in `templates/templates/<name>-template.twig` ([example](https://github.com/grrr-amsterdam/wordpress-scaffold/blob/master/web/app/themes/wordpress-scaffold/templates/templates/example-template.twig))

---

See also:

- [Timber documentation](https://timber.github.io/docs/guides/custom-page-templates/) on Custom Page Templates