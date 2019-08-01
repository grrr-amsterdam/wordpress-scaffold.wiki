Deployments should be done by calling the `deploy.sh` wrapper script:

```sh
# Deploy the current branch
$ sh deploy.sh <environment>

# Deploy a specific branch/tag (this is required for production)
$ sh deploy.sh <environment> <branch/tag>
```

Tip: create a `deploy` alias for `sh deploy.sh`.

---

See also:

- [Settings up deployments](Settings-up-deployments) if any issue arrises