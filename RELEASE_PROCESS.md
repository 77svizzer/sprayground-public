# Release process

This repository is intentionally separate from the private development repository.

1. Finish and test a build in the private repository.
2. Check that the installer, portable ZIP and checksums contain only approved release files.
3. Create an annotated version tag in the private repository.
4. Upload the three files to a release with the same tag in this public repository.
5. Check that the release page opens in an incognito browser and that no source, secrets or unreleased assets are attached.

The public repository is for distribution. Development branches, source code and private assets belong in the private repository.
