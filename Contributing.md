# Contributing Guide

## Release Strategy

This repo has a specific release flow that goes something like this:

1. A `dev/vX.X.X` branch is created from main. These branches do not produce releases and may sometimes be broken and non-functioning.
1. Changes on the `dev/vX.X.X` branch should be done through pull requests on a feature branch named such as `my-new-feature`
1. Once a `dev/vX.X.X` branch is ready, deployable, tested, and reasonably stable - it can be promoted to a `beta/vX.X.X` branch (with the same version number).
1. A `beta/vX.X.X` branch will automatically create beta releases with binaries on the release page. Any bug fixes or functional changes needed for a beta release should go through another `dev/vX.X.X` branch and promotion process. Non-functional changes such as readme/config/workflow changes can be done via a pull request to `beta/vX.X.X` from a feature branch such as `update-workflow`
1. The same process and rules should occur for `stable/vX.X.X` branches once stable has been reached -- requiring bugfixes to propagate from `dev/vX.X.X` to reach stable.

Note: One big difference in the release process for `stable/vX.X.X` and `beta/vX.X.X` branches will be **the release cadence**. The releases for `stable/vX.X.X` branches **should be separated by weeks and may skip minor versions**. For example, a `beta/v1.1.1` release may be superseded by a `beta/v1.1.2` release -- and consequently, a `stable/v1.1.1` may never get promoted because a newer more "stable` `stable/v1.1.2` exists. Furthermore, initial minor versions (eg `stable/vX.X.0`) are **unlikely** to make it to stable because there will likely be additional minor version updates that occur within the "weeks" wait period between stable releases.

## Github Workflow For Releases

Release automation happens via github actions. These actions happen in these forms:

1. Automated tests
   - Every branch gets "regular tests" which are unit tests that ensure code compiles and passes basic tests
   - Every branch gets "regular tests" in the form of linting -- meaning automatic code checks to ensure standards are being met.
   - Pull Requests get an additional "playwright test" which is more of an integration test that compiles and runs the build in a docker container and tests functionality in the UI automatically -- such as creating users, viewing files, moving files, etc.
1. Automated releases
   - `stable/vX.X.X` and `beta/vX.X.X` branches automatically generate releases, which are found on Git Hub, these releases automatically get binary files added based on goreleaser configuration.
   - `main` branch does a simple `latest` docker image update -- which will build and tag the `latest` docker image using whatever is the latest beta tag (for right now, there are no stable tags).

## Contributing as an unofficial contributor

If you would like to contribute, please open a pull request against `main` branch and an official contributor may comment and change the base to a current `dev/vX.X.X` branch in progress to add the feature.

A PR is required to have:

1. A clear description about why it was opened
2. A short title that best describes the issue.
3. Test evidence for anything that is not self-evident or covered by unit tests.

Unit tests should be updated to pass before merging. So, the best way to handle this is to create a fork and test your changes there, then open a pull request against this repo. You can also create a draft pull request if it is not fully ready.

> Note: You can run local linting and unit tests locally via `make` commands. You may need to first run `make setup` to install dev tools, then `make check-all` to run unit tests and linting. 

You can run `make run` to compile and run locally. This will use the `backend/test_config.yaml` (which is created during `make setup`), which you can tweak and update at any time for testing, changes will not get committed to git.

## Contributing as an official contributor

Official contributors do not need to fork the branch because they have access to the repo. So, an official contributor would follow all release strategy as well as answering github questions and handling incoming pull requests from forks.

## Contributing without code changes

You may want to contribute, but don't have the means or time to submit code pull requests. Thats ok, you can still contribute by engaging on github via github issues, discussions, and (eventually) discord.

Please don't hesitate to open an issue for any ideas you have, but don't want to open a pull request directly for whatever reason.