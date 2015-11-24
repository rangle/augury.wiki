## Overview

This document hopes to address issues (reported and unreported) raised by developers trying to setup a developing environment and become handy documentation for making changes to the codebase.

Sections
* [getting-started](https://github.com/rangle/batarangle/wiki/Developer-Guide#getting-started)
  * [download](https://github.com/rangle/batarangle/wiki/Developer-Guide#download)
  * [using-git](https://github.com/rangle/batarangle/wiki/Developer-Guide#using-git)
  * [building-and-testing](https://github.com/rangle/batarangle/wiki/Developer-Guide#building-and-testing)

## Getting Started

It would be very beneficial if you plan on making changes to the codebase to go over the [Batarangle Architecture](https://github.com/rangle/batarangle/wiki/Batarangle-Architecture) first, or at least have them as reference.

#### Download

1. Fork the repo and create your branch from `master`.
2. Add rangle/batarangle to your remotes `git remote add upstream git@github.com:rangle/batarangle.git`.
3. After cloning to local directory, create your own branch.

#### Using Git

Here at Rangle we strive to adhere to the following [guidelines](http://rangle.io/guidelines/#9.1.). It is expected that any PR that is made will be branched off a forked rangle/batarangle master and have a sensible name with a "feature/bug/chore" prefix (e.g. feature-colour-picker).

Run `git fetch upstream` - if there are changes to rangle/batarangle.  
Run `git rebase upstream/master` - to fast forward your local branch to upstream.

Don't forget to squash your commits. [git-scm.com](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)

#### Building and Testing

1. Run `npm install`.
2. Run `npm run build` (errors related to typing files conflicts can be ignore for now).
3. Navigate to chrome://extensions and enable Developer Mode.
5. Choose "Load unpacked extension".
6. In the dialog, open the directory you just cloned.