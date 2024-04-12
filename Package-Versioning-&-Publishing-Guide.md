We use the changeset package to handle package versioning and publishing. These are the steps you should follow to version and deploy packages.

## Version Bump

- Create a new release branch (release/YYYY-MM-DD) from develop.
- Run `npx changeset`.
- Select the packages you wish to update the versions of.
- Check the changes with `npx changeset status --verbose`.
- If you're happy with the changes run `npx changeset version`.
- Run `npm run build`.
- Commit the changes.
- Create a pull request for `develop` and `master`.
- Wait for test and lint actions to pass.
- Review the PR and merge into `develop` and `master`.

## Publishing

- Checkout the `master` branch.
- Run `npx changeset publish`.
- Push code.