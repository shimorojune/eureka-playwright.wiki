# Update repository in `package.json`:
![image](https://github.com/user-attachments/assets/25c094ab-1ca5-4e16-8bc0-5e80aa2d1cf3)

# Dependencies update:
Need to update all dependencies for `playwright-core` and `playwright` to align with the release asset location.
Instead of changing each `package.json` file, we can piggyback on the `--ensure-consistent` script playwright already has.
![image](https://github.com/user-attachments/assets/2ec3ab06-916a-49f4-85e6-9f7d1fcaf1df)

# Semantic-Release setup:
1. Install semantic-release package and all required plugins.
2. Create `release.config.js` file for semantic config.

# When upgrading playwright package version:
When we update the underlying playwright package version, we need to also update the new version data in these places manually:
1. `~\eureka-playwright\utils\workspace.js`: Set version in the playwright and playwright core URL which we use when downloading them as dependencies or dev-dependencies. 
2. `~\eureka-playwright\release.config.js`: Set the `tagFormat` value to represent the new version data.
3. `~\eureka-playwright\utils\update-package-version.js`: Set the `tagFormat` value to represent the new version data.
