By default, ACF stores all fields in the database. This doesn't work when you have multiple developers and environments. Therefore we're using the [local JSON](https://www.advancedcustomfields.com/resources/local-json/) feature, which means all added or updated field groups are save inside a `acf-json` folder inside the theme.

### Synchronization actions

Updates to field groups are stored in the repository. This means they get _spawned_ or _applied_ as soon as the change is available in the application. 

- When deploying, no synchronization is needed on the server
- When syncing locally, you'll need to sync!

### Caveats

- If you pull new commits with changes to files in the ACF JSON folder, they will be immediately available for use in templates and the CMS. 
- They will NOT be visible in the overview of `Field Groups`. You will need [sync them](https://www.advancedcustomfields.com/resources/synchronized-json/) manually.
- If you save fields locally, without having synced new changes first, you risk the chance of overwriting changes of others. Always check your changes, especially if they're made to huge groups like `Flexible Content`!
- We've constructed a warning mechanism to warn developers if new changes are unsynced (see `Grrr\Acf\SyncWarning`).

Note: we've tried automated synchronization, but this has led to unexpected results, and doesn't play nice with multilingual or multisite setups.