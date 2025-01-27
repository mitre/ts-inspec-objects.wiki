1. Update the version number in the package.json file. You can do this on the main branch or on another branch and merge to main.
  - Reference https://semver.org/ for how to update the version number.
2. Commit the new package.json file. You can do this on the main branch.
3. Go to the [release page](https://github.com/mitre/ts-inspec-objects/releases)
4. Click on the newly created `Draft` release button (the release numeric value)
5. On the release page, click on the edit button. Ensure that the title matches the tag version number.
6. Make any necessary comments on the release notes (follow the previous release comment pattern).
7. Check the `Set as the latest release` button.
8. Click the `Publish` release button.
9. (Optional) If it is desired to immediately update the SAF CLI with the newest dependency for ts-inspec-objects, update the tag in the `package.json` of the SAF CLI with `@mitre/inspec-objects: "^<new-version>"` and release the SAF CLI using [the release instructions](https://github.com/mitre/saf/wiki/Creating-a-Release-of-the-SAF-CLI).