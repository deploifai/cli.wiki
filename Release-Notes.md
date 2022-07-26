# Release Deploifai CLI

Deploifai CLI is released as a package on the Python Package Index, more commonly known as [pypi](https://pypi.org).

## Step 1: Create a new git tag

Create a new git tag for the new version, and attach a release message.

```shell
git tag -a <version> -m '<message>'

# for example
git tag -a v0.2.0 -m 'Release v0.2.0'
```

## Step 2: Push git tags

Push git tags to GitHub.

```
git push --tags
```

The tags would be used to create a new release.

## Step 3: Create a release

Create a new [release](https://github.com/deploifai/cli/releases).

1. Select the appropriate git tag representing the new package version.
3. Auto-generate the change log.
3. Publish the release.

The package would be built and published with GitHub actions.