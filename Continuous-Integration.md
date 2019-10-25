# Continuous Integration

## Branching

Feature branches should be short-lived and integrated back into a shared branch as frequently as possible.

## Tagging Docker Images

It is recommended to tag Docker images with the short hash of the Git commit the image was built from. This creates a sufficiently unique tag for each image, makes it easy to determine which state of the application the image represents, and makes it easy to roll back to previous builds.

Tags by branch name or stable tags can be used but they complicate attribution and rollback.

## Setting Up Quay.io

A quick way to get up and running with CI is to use [Quay.io](https://quay.io/) for automated Docker image builds. Automated builds can be linked to GitHub repository push events with Slack webhook notifications on build events.

This doesn't give much flexibility with tagging or allow for extra testing but it does ensure that the image will build and is available in the registry.

## Setting Up CircleCI

[CircleCI](https://circleci.com/) is our preferred tool for setting up CI. We use it for building, testing, publishing, and deploying changes.

### Useful Jobs

* Build, tag, and publish Docker images using [our orb](https://circleci.com/orbs/registry/orb/upenn-libraries/docker-publish), based on the official [Docker orb](https://circleci.com/orbs/registry/orb/circleci/docker).
* Check the repository for leaked secrets with [Gitleaks](https://github.com/zricethezav/gitleaks) using [our orb](https://circleci.com/orbs/registry/orb/upenn-libraries/gitleaks).
* Test Ansible roles with [Molecule](https://molecule.readthedocs.io/en/stable/).

### Recommended Settings

* Enable pipelines. This is necessary to work with version 2.1 configs.
* Auto-cancel redundant builds.
* Only build PRs if you're branching off of the default branch for the repo.
* Set up webhook notifications for successful and failed workflows.

## Examples

At the time this page was written, the [`metridoc-rails`](https://github.com/metridoc/metridoc-rails) repository provides a good example of our preferred CI practices.
