Before releasing, ensure that you're on the `master` branch. Run all tests and ensure that they pass. Also check the [continuous integration workflow](https://github.com/ProjectMirador/mirador/actions/workflows/node.js.yml) to make sure tests are passing.

```
$ npm run test
```

1. Update the version number in `./package.json`. Note: Mirador uses [Semantic Versioning](https://semver.org/) to determine version numbers, commit the change, and push it up as a branch. Then, make a pull request for the change to allow for community review of the proposed next version number.
   ```json
   {
     "name": "mirador",
     "version": "{major}.{minor}.{patch}",
     ...
   }
   ```

1. Start drafting GitHub [release notes](https://github.com/ProjectMirador/mirador/releases/new) for the tag. Make sure to use the same tag version that was just updated and target the correct branch. Here is a useful template to get started.

      ```code
      [Commit History](https://github.com/projectmirador/mirador/compare/v3.x.0...v3.x.0) | [Milestone](https://github.com/projectmirador/mirador/issues?q=milestone:{milestone here})

      (anything important about this release, themes, etc)

      ### New Features and improvements

      (#ticketnumber and a human-readable description of the ticket, usually the ticket title. If the ticket title doesn't make sense, either edit the ticket directly, or provide an alternative title here)

      ##  Bug Fixes

      ### Upgrade Notes

      (anything special that needs to be called out)
      ```
      ![screen shot 2019-03-06 at 7 16 53 am](https://user-images.githubusercontent.com/1656824/53887610-e1334000-3fdf-11e9-943c-b9f1fc2ea2f5.png)

1. Create a git tag locally and push it up to GitHub

```bash
$ git tag v3.x.x
$ git push origin v3.x.x
```

1. Release the npm package 

    **Make sure you are first on the `main` branch.**
    **ALWAYS BUILD THE PACKAGE FIRST**
```
npm run build
```

    **Note:** if you are shipping an alpha or beta version, add the appropriate argument
     ```bash
     $ npm login
     # --dry-run to try it out first without actually doing it
     $ npm publish --tag alpha
     ```

    If you are shipping a regular version of Mirador, use the following:
      ```bash
      $ npm login
      # --dry-run to try it out first without actually doing it
      $ npm publish
      ```
1. Publish the GitHub release
      
      ![screen shot 2019-03-06 at 7 16 53 am](https://user-images.githubusercontent.com/1656824/53887741-248dae80-3fe0-11e9-9efe-4311b19c4aa4.png)

1. Send release announcement to Mirador community
2. Update related repositories: the core plugins (share, download, and image-tools), and the integration repo, to use the new version.
