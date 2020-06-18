Before diving into the details, here's how you can publish a new version.

> The process described in this page is mostly influenced by this official Spinnaker [example plugin](https://github.com/spinnaker-plugin-examples/pf4jStagePlugin).

```
# Make sure you are on the `master` branch.
git checkout master

# Get the latest.
git pull origin master

# Create a new tag 
git tag -a vx.y.z -m "Release vx.y.z"

# Lastly, push the new tag.
git push origin vx.y.z
```

When a new tag is pushed, the `release` GH Actions worfklow will be [triggered](https://github.com/pulumi/spinnaker-preconfigured-job-plugin/blob/master/.github/workflows/release.yml#L6), which will build the new version as well as publish a new release.

Let's see how publishing a new release works:

![spinnaker-plugin-publishing](https://user-images.githubusercontent.com/1466314/85068830-ecc06100-b167-11ea-9b4f-b5b1cae05752.png)
