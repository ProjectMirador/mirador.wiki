## Prepare
Before releasing, ensure that you're on the `main` branch. Run all tests and ensure that they pass. Also check the [continuous integration workflow](https://github.com/ProjectMirador/mirador/actions/workflows/node.js.yml) to make sure tests are passing.

```
$ npm run test
```

## Record the new version in `package.json` and `package-lock.json`
Note: Mirador uses [Semantic Versioning](https://semver.org/) to determine version numbers.

1. Locally, prepare a PR to update the version number in `./package.json` and at the top of `./package-lock.json`. I usually create a local branch that will NOT conflict with the Github tag name (explained below). The only rule here is don't name your branch `v4.x.x`.
2. You can hand-edit `package.json` with the new version number and then run `npm i --package-lock-only` to update `package-lock.json`
2. Add and commit these changes locally: `git commit -m "Bump version to 4.x.x`"
4. `gh pr create` -- or create the PR in your preferred manner
5. Get this PR merged into `main`. Once main is on this version number, you can proceed to next steps.
6. Note: it will be cleanest if you refrain from merging other PRs into main until this process is done. That way, your last commit message of "Bump version to 4.x.x" will align with the tag.

## Create a Github tag for this version
1. On your local branch, **check out the `main` branch again**, and pull the latest code (you may have been on your `version4.x.x` branch from the previous section's work).
3. MAKE SURE YOU ARE BACK ON THE MAIN BRANCH WITH THE LATEST CONTENTS!
4. Create the tag: `git tag v4.x.x`
3. Push the tag: `git push origin v4.x.x`

## Prepare the package for release to `npm`
1. Run `npm ci` -- this command respects absolutely whatever is in `package-lock.json`, which is not true of the `npm install` command.
2. `npm run clean` -- cleans the dist folder
3. `npm run build` -- rebuild dist folder
4. `npm login` -- get ready to release
5. `npm publish --dry-run` -- don't worry, this is safe. **READ** the output of this command. Make sure the version looks correct according to all the steps above.

```bash
npm notice Tarball Details
npm notice name: mirador
npm notice version: 4.2.4
npm notice filename: mirador-4.2.4.tgz
npm notice package size: 3.9 MB
npm notice unpacked size: 17.5 MB
npm notice shasum: 02ba890839555f81f1c46aab486ca1973468b516
...
```

**Note:** if you are shipping an alpha or beta version, add the appropriate argument
```bash
 npm publish  --dry-run --tag alpha
```
## Publish the release on `npm`

1. Actually publish when ready: `npm publish`

## Publish the release on Github
1. Go into the Github Releases area of the UI
2. Click on the Tags toggle
<img width="242" height="60" alt="Screenshot 2026-09-02 at 3 08 15 PM" src="https://github.com/user-attachments/assets/8360c36e-3b79-4659-bdc7-96bb7357b619" />

3. Your new tag should be at the top of the list. Click the `...` menu, and then click "Create release from this tag"
4. On the Release edit screen, name your release `v4.x.x` to match the tag
5. Use the "Generate Release Notes" button -- if desired, reorganize or add to this. Consider describing the following categories of changes:
     - Breaking changes
     - New Features and improvements
     - Bug Fixes
     - Upgrade notes

## Follow-on work
Every time we release, there is follow-on work. As of now (September 2026) these are the dependent repositories that require follow-on upgrades:

### 1. [Mirador integration repository](https://github.com/ProjectMirador/mirador-integration)
- This repository is a key space for testing. It is a great idea to quickly/immediately test the new version in this environment; it should surface any issues.
- You will need to check out the repository, `npm install` the new version, and look around locally.
- Then PR the new version into `mirador-integration` `main` for future reference 
 

### 2. Core plugins: Share, Download, Image-Tools
- Requires updating `package.json` for these codebases, and testing each application with the new version.
- Then, if the upgrade is significant enough, you must follow the same process above to release a new version of each plugin

### 3. Mirador website
- For minor version updates, this should be automatically incremented on `npm install`. See https://github.com/ProjectMirador/mirador-website/blob/772afb82633a1daacb90082c2b7c7f9c9eda54ed/package.json#L13
- You will need to check out the repository, `npm install` the new version, and then PR that into `mirador-website` `main`. Once merged into main, it will automatically deploy with the new version.


## Community announcement
If this is a significant version, make announcements on Slack, at the Community call, and other channels
