Welcome to the Jenkins Infrastructure wiki!

# Table of Contents

## Branching Strategy

### Main Branches
#### main
This branch should always represents the production ready state of the app.
#### develop 
Reflects the state with the latest delivered development changes for the next release.

---

### Supporting Branches
#### Feature branches
Used to develop new features for the upcoming or a distant future release.

- May branch off from: `develop` 
- Must merge back into: `develop`


##### Creating a feature branch
When starting work on a new feature, branch off from the `develop` branch.
```bash
$ git checkout -b feature-name develop
```

##### Incorporating a finished feature on `develop`
```bash
# Checkout develop branch
$ git checkout develop

# Merge the feature into develop (no fast-forward)
$ git merge --no-ff myfeature

# Delete your feature branch
$ git branch -d myfeature

# Push to remote
$ git push origin develop
```
#### Release branches
Supports the preparation of new production release. Allows for minor bug fixes and version bump. This clears the `develop` branch to receive feature for next release.

- May branch off from: `develop` 
- Must merge back into: `develop` and `main`
- Naming convention: `release-*`

##### Creating a release branch
Branch off from develop branch. With the previous release version in mind, bump the version for new release.
```bash
$ git checkout -b release-1.2 develop

# Bump the version and commit the code.
$ git commit -a -m "Bumped the version number to 1.2"
```

##### Finishing the release branch
```bash
# Checkout main branch
$ git checkout main

# Merge the feature into main (no fast-forward)
$ git merge --no-ff relase-1.2

# Tag the release
$ git tag -a 1.2

# Push to remote
$ git push origin main
$ git push --tags

# Checkout develop branch
$ git checkout develop

# Merge the feature branch into develop
$ git merge --no-ff release-1.2

# Delete the feature branch
$ git branch -d release-1.2
```