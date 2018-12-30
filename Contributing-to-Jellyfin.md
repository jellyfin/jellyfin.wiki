Thank you for your interest in contributing to Jellyfin! We are a community project made up of volunteers doing our best to keep a Free Software version of Emby alive and moving forward.

This document describes how to contribute to Jellyfin via GitHub, and is applicable to anyone who might wish to open up an issue or do a pull request. Please give it a read-through first.

Before contributing it is advised to read over our [coding style guide](https://github.com/jellyfin/jellyfin/wiki/Jellyfin-Coding-Style) to ensure consistent coding as well as name usage.

## How can I contribute?

If you're a .NET C# or Javascript developer, please feel free to jump right in - we can use all the help we can get! A section on our Pull Request policy is below.

If you're not a developer, please consider helping out by contributing documentation, testing the latest releases and reporting bugs, or by telling your friends about the project! Any little bit helps.

## Issues

Issues should be one of three things:

1. A software bug with Jellyfin.
2. A feature request or suggestion.
3. A task to be done with Jellyfin.

All other discussions should be directed towards the [Jellyfin Riot channel](https://matrix.to/#/#jellyfin:matrix.org), the [Jellyfin development Riot channel](https://matrix.to/#/#jellyfin-dev:matrix.org), or [our subreddit](https://reddit.com/r/jellyfin).

When writing an issue, please ensure you capture as much relevant detail as possible - having to request additional information just leads to wasted time. Please include any log output, configuration options, and system details you can get in the initial issue, and provide anything requested as quickly as possible.

## Pull Requests

We adhere to a fairly standard fork-and-PR model of development:

1. Fork a copy of the Jellyfin repository to your own user.

2. Make your changes on a local feature branch of your copy of the repository.

3. Submit a pull request from your feature branch back to the upstream `dev` branch. PRs that target `master` will be changed to target `dev`, so please double-check this when submitting.

Please ensure you provide a detailed explanation, in each pull request discription, of what problems the PR solves (with action keywords and links to issue numbers if possible), and how the PR solves them. This aids both in review, as well as in future understanding of why a given set of changes were made. More detail is always better here. Also please ensure that if your issue fixes an issue (or several issues), that you explicitly reference this, preferably with the `closes` or `fixes` keywords, e.g. `Closes #199`, in the original description.

All PRs to the `develop` branch require review by at least 1 member of the core team. Once that is done, if the PR is not tagged with the WIP label, it should be merged by the reviewer if able. We do however encourage reviews from any contributor as more eyes always helps.

Merges from `develop` back into `master` will occur when needed, and must be reviewed by at least 2 members of the core team. Once that is done, a third core team member should review the reviews and merge the commit.

### Example setup procedure on Linux with GitHub SSH access:

1. On GitHub, "Fork" the Jellyfin repo to your own user.
2. From your copy, clone it down: ```git clone git@github.com:yourname/jellyfin.git```
3. Add the "upstream" remote: ```git remote add upstream git@github.com:jellyfin/jellyfin.git```
4. Initialize submodules: ```git submodule update --init```
5. Update your local branches against upstream `master`/`dev`): ```git fetch --all && git rebase upstream/<BRANCH>```
5. Do new development in a local feature branch off of `dev`: ```git checkout dev && git checkout -b my-feature```
6. Push up your local feature branch once ready: ```git push --set-upstream origin my-feature```
7. On GitHub, do a PR against `dev`.

## CONTRIBUTORS.md

If it's your first time contributing code, please add yourself to the `CONTRIBUTORS.md` file at the bottom of the `Jellyfin Contributors` section. While GitHub does track this, having the written document makes things clearer if the code leaves GitHub.

## Developer Access

Currently the core team consists of @joshuaboniface, @nvllsum, @JustAMan, @dcrdev, and @anthonylavado. At least one of the core team members is required to merge code. We may augment this team in the future at our discretion, but for now we seek to keep this team a small group while we establish ourselves.