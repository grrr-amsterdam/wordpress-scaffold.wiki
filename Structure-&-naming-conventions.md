

### Naming field groups

We follow a strict naming convention, depending on where the field group is linked to:

- `Block › <Name>`: used for blocks which are cloned in flexible content
- `Page › <Type>`: used for groups linked to `Front Page` or `Posts`
- `Partial › <Name>`: used for partials which are cloned inside other groups
- `Post Type › <Name>`: used for post types
- `Option › <Name>`: used for (theme) option pages
- `Template › <Name>`: used for custom page templates

### Modularity

We try to keep our field groups [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself). This means that if there's shared functionality between groups, it's probably better to create a _partial_ for it. This way you can [clone](https://www.advancedcustomfields.com/resources/clone/) it into the groups using the fields, and you only need to update it once.

---

See also:

- [Clone](https://www.advancedcustomfields.com/resources/clone/) in the ACF documentation