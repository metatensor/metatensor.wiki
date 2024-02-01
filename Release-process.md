See https://lab-cosmo.github.io/metatensor/latest/devdoc/versions.html for more information on the versioning scheme of metatensor.

Here are the steps to follow when doing a new release of any of the packages:

1. Update the relevant version numbers in code
2. Commit, send a pull-request with the version number changes, merge it once CI is happy
3. Tag the merged commit with the right tag & push the tags to github
4. Github Actions should attach wheels and C++ tarballs to the tag and create the corresponding release automatically
    - check that the version number of all artefacts is right
    - check that the documentation got uploaded to `https://lab-cosmo.github.io/metatensor/<tag>`
5. Edit the release with extra information (pre-release, list of changes and contributors, …)
6. If updating Python packages: download the wheels and sdist from the release, and upload them to PyPI with twine
7. If updating the Rust package: run `./scripts/package-core.sh` and then `cargo publish --allow-dirty` from the `metatensor/` sub directory
8. Update the documentation with links to the new versioned API reference pages.