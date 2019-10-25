# Continuous Deployment

Continuous deployment will require the practices described in the [Continuous Integration](Continuous_Integration) wiki page.

## CircleCI

[CircleCI](https://circleci.com/) is our preferred tool for setting up CD. We use it for building, testing, publishing, and deploying changes. See the [Continuous Integration](Continuous Integration) wiki page for recommended settings and jobs.

## SSH Bastion

CircleCI accesses our infrastructure through a secure, hardened SSH bastion host using the `ProxyJump` SSH config setting. From there it can run Ansible commands on a limited section of our infrastructure to deploy changes. See the [CircleCI Deploy Config](https://gitlab.library.upenn.edu/cicd/circleci_deploy_config/blob/master/ansible/inventories/production/hosts) repo for more information on architecture, integration, and usage.

## Examples

At the time this page was written, the [`metridoc-rails`](https://github.com/metridoc/metridoc-rails) repository provides a good example of our preferred CI practices.
