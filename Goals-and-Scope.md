# Goals

* Rename the default branch of GitHub repositories within the 6RS GitHub organization from `master` to `main`
* Update branch protection rules
* Update PR base targets
* Update 6RS development environment scripts (infrastructure) to automagickly switch from `master` to `main`
* BONUS: Document next steps and future actions to take, such as updating READMEs and removing black-whitelist and master-slave terminology from our source code

# Scope

* As many repositories as possible
* Avoid any repositories that will be potentially hard to fix, e.g. ros (partially because of the jenkins build setup)

## Affected Components

* Github
* CircleCI
* CodeCov
* Jenkins
* Terraform
* Atlantis

## Other Considerations

* Chuck resin app https://github.com/6RiverSystems/chuck-resin-web https://github.com/6RiverSystems/chuck-resin-app
* Update internal tools (infrastructure, 6mon) to be aware of new branches
* Changes to Homebrew, if needed
* QA Bot https://github.com/6RiverSystems/qa-github-bot

## Limitations

* We cannot change the default branch name used by `git init` or a new GitHub repository. For this reason we will provide a document on the 6RS wiki about creating a new repo, and we will list the steps to rename the default branch from `master` to `main`
