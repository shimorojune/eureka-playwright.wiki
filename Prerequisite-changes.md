# Update repository in `package.json`:
![image](https://github.com/user-attachments/assets/25c094ab-1ca5-4e16-8bc0-5e80aa2d1cf3)

# Dependencies update:
Need to update all dependencies for `playwright-core` and `playwright` to align with the release asset location.
Instead of changing each `package.json` file, we can piggyback on the `--ensure-consistent` script playwright already has.
![image](https://github.com/user-attachments/assets/377c00a9-9f16-4325-a48c-1113c1267ff9)

# Semantic-Release setup:
1. Install semantic-release package and all required plugins.
2. Create `release.config.js` file for semantic config.