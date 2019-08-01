Sometimes you need a specific template for regular pages. In that you can use _custom page templates_, which can be chosen in the _Page Attributes_ metabox on any page and post types that support it.

### Adding a custom page template

- Create a called `template-<name>.php` ([example](https://github.com/grrr-amsterdam/wordpress-scaffold/blob/master/web/app/themes/wordpress-scaffold/template-example.php)), and make sure the name of the template is in the PHP comment in top of the file
- Create a Twig template in `templates/templates/<name>-template.twig` ([example](https://github.com/grrr-amsterdam/wordpress-scaffold/blob/master/web/app/themes/wordpress-scaffold/templates/templates/example-template.twig)), and reference it from the PHP template
- In the CMS add the template to anything that allows setting a custom template via the _Page Attributes_ metabox

Note that changing the name of the PHP template removes it from any linked page and ACF groups.

---

See also:

- [Timber documentation](https://timber.github.io/docs/guides/custom-page-templates/) on Custom Page Templates