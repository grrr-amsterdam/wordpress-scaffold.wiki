Paid plugins cannot be required by Composer, which means they'll need to be added to the repository.

### Adding a paid plugin

- Add the plugin to the `web/app/plugins/` folder
- Exclude it from the `.gitignore`, by adding: `!/web/app/plugins/advanced-custom-fields-pro`