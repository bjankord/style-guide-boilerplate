# Release Process

- Update the version to what you are releasing first in the package.json file.
- Go to https://github.com/bjankord/style-guide-boilerplate/releases/new
- Enter the tag you a releasing, example 'v4.0.0' and then pick “Create new tag”
  - Target: main
  - Release title: v4.0.0
- For release notes: Write your own or click “Generate release notes.”
- Check “Set as a pre-release.” when doing a release candidate.
- Check “Set as the latest release” when doing a full release.
- Click Publish release.

Next

- Go to the Actions tab and click on the publish run. Approve the publish step.
- This will check the git tag against the version in the package.json file, runs npm ci, typecheck and tests, then publishes the package to npm.
- You should then be able to see the package published on npm
- The npm package page should also show a provenance badge.
