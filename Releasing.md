Welcome, dear fellow release manager! You came to this page to see how to release the application, right? Let me tell you the good news: a fair bit of it is automated, you just need to stick to a short process.


## About

cf-control uses [uploadtool](https://github.com/probonopd/uploadtool) to automate the creation of binaries and the upload to the GitHub release page. Binaries are uploaded automatically only when:

- building a commit on the `master` branch (to a temporary tag/pre-release called `continuous`)
- tags (creating a prerelease or release depending on the name)

There's two key advantages in this: the creation of artifacts is well defined and it is ensured that it's done with the same settings every time, and there's no need for a release manager to take any action other than trigger the build, wait for the upload, then insert the changelog.

There's a few banana skins on the path, so please stick to the following instructions.

**Note:** all releases are "created by the same user". This is due to how uploadtool works, it needs a personal access token. We have not (yet) created a bot user on GitHub for the task, so it looks like the ever same person creates all the entries on the GitHub release page. This is expected and normal behavior.


## Create release candidate

**TL;DR:** create a tag called `sprint-XX-rc`, wait for Travis to build and upload the binaries, (optionally) edit the release description on GitHub and insert the changelog

To create a release candidate, all you have to do is create a tag with a special name. Due to how uploadtool works, it takes the name of a tag to decide whether to create a release or a prerelease on GitHub. Of course, it's not a big deal to change the type of a release, but if you stick to the naming scheme, you don't even have to. Just include the term `-rc` in your tag name.

You can create the tag on GitHub or locally and push it, it doesn't matter at all. Just make sure the tag is known to GitHub. That'll trigger a Travis build.

Once the tag build has finished, Travis should have called uploadtool to automatically create the release on the GitHub release page. Now, if you want to, you can edit the description and e.g., insert the changelog. Please do not remove the Travis build log link, it's often useful to have that nearby.

**Note:** uploadtool overwrites an existing release description with the build log link. You should wait for the build to finish before changing the description of a GitHub release. Otherwise, it may be lost. (It makes sense to have a backup of the changelog around, too).

That's it! Your prerelease is now finished.


## Create release

**TL;DR:** create a tag called `sprint-XX-release`, wait for Travis to build and upload the binaries, edit the release description on GitHub and insert the changelog

Creating a release is basically the exactly same process as with the prereleases. The only difference is the tag name. uploadtool uses a blacklist/whitelist approach to decide whether a tag should become a prerelease or a regular release, i.e., it creates a prerelease only if it matches a set of special keywords, otherwise it creates a regular release.

Please refer the release candidate guide for a detailed description of the process.
