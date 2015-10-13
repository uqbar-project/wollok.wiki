# Releasing Wollok

## Build

Wollok build is headless through maven and tycho plugin.
The build produces 3 different artifacts:
* **Update Site:**
* **WDK:**
* **Products:**

## Maven Profiles

// TODO

## Travis CI / CD

// TODO

## Releasing

So basically to release is to run maven install using our specific profiles.
And Travis already knows how to do this automatically when we push a tag.
So to release you just need to do the following:

_(Note: Eventually this may be done automatically by maven release plugin. But currently that is not working so here we are like doing the release manually)_

```
git co master
git pull

# fix version in poms
mvn versions:set -DnewVersion=1.2.0
git add .
git ci -m "Releasing v1.2.0"
git push

git tag v1.2.0
git push --tags
```

Then wait for Travis to run the build. You should be able to download the new packages and install from update sites.

Notes:
* Replace "1.2.0" with the actual version you want to release. In this case the poms had the "1.2.0-SNAPSHOT" version, so you MUST use "1.2.0" _(notices that this procedure requires that you have previously set the version to all manifests, features, product, etc.. to the same version that you are releasing. For doing that refer to changeVersions.sh script)_
* Make sure you don't have any local changes
* You must comply with the tag convention **vX.Y.Z**