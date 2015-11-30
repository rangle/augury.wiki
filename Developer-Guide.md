## Overview

This document hopes to address issues (reported and unreported) raised by developers trying to setup a developing environment and become handy documentation for making changes to the codebase.

Sections
* [getting-started](https://github.com/rangle/batarangle/wiki/Developer-Guide#getting-started)
  * [download](https://github.com/rangle/batarangle/wiki/Developer-Guide#download)
  * [using-git](https://github.com/rangle/batarangle/wiki/Developer-Guide#using-git)
  * [building-and-testing](https://github.com/rangle/batarangle/wiki/Developer-Guide#building-and-testing)
* [general](https://github.com/rangle/batarangle/wiki/Developer-Guide#general)
  * [coding-style](https://github.com/rangle/batarangle/wiki/Developer-Guide#coding-style)
  * [recommendations](https://github.com/rangle/batarangle/wiki/Developer-Guide#recommendations)
* [making-changes](https://github.com/rangle/batarangle/wiki/Developer-Guide#making-changes)
  * [front-end](https://github.com/rangle/batarangle/wiki/Developer-Guide#front-end)
    * [components](https://github.com/rangle/batarangle/wiki/Developer-Guide#components)
    * [actions](https://github.com/rangle/batarangle/wiki/Developer-Guide#actions)
    * [stores](https://github.com/rangle/batarangle/wiki/Developer-Guide#stores)
* [issues](https://github.com/rangle/batarangle/wiki/Developer-Guide#issues)
  * [known-issues](https://github.com/rangle/batarangle/wiki/Developer-Guide#known-issues)
  * [reporting-issues](https://github.com/rangle/batarangle/wiki/Developer-Guide#reporting-issues)

***

## Getting Started

It would be very beneficial if you plan on making changes to the codebase to go over the [Batarangle Architecture](https://github.com/rangle/batarangle/wiki/Batarangle-Architecture) first, or at least have them as reference.

### Download

1. Fork the repo and create your branch from `master`.
2. Add rangle/batarangle to your remotes `git remote add upstream git@github.com:rangle/batarangle.git`.
3. After cloning to local directory, create your own branch.

### Using Git

Here at Rangle we strive to adhere to the following [guidelines](http://rangle.io/guidelines/#9.1.). It is expected that any PR that is made will be branched off a forked rangle/batarangle master and have a sensible name with a "feature/bug/chore" prefix (e.g. feature-colour-picker).

Run `git fetch upstream` - if there are changes to rangle/batarangle.  
Run `git rebase upstream/master` - to fast forward your local branch to upstream.

Don't forget to squash your commits. [git-scm.com](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)

### Building and Testing

1. Run `npm install`.
2. Run `npm run build` (errors related to typing files conflicts can be ignore for now).
3. Navigate to chrome://extensions and enable Developer Mode.
4. Choose "Load unpacked extension".
5. In the dialog, open your batarangle directory.

You can test out the extension with a quick example app. In a different terminal window:

1. Navigate to **batarangle/example-apps/todo-mvc-example**.
2. Run `npm install`.
3. Run `npm install http-server` - if you don't have it already.
4. Run `http-server` on the todo-mvc-example root folder.

***

## General

The codebase is written with [Typescript](http://www.typescriptlang.org/). You should get acquainted with it if you'd like to better understand or make changes to it.

### Coding Style

* Use semicolons
* Commas last
* 2 spaces for indentation (no tabs)
* Prefer ' over "
* 80 character line length

More information can be found in tslint.json file of the Batarangle repository. TypeScript linter is part of our build task and will run in either npm run build or npm start.

### Recommendations

* Batarangle's `npm start` script sets up webpack to run with a watcher on your files, so when you make changes, you don't have to rebuild the extension (it'll do it for you).
* If the app becomes unresponsive, or a change is not visible, you might need to close and reopen chrome's dev tools.
* Failing the above, you might have to go to `chrome://extensions` and click on the **Reload** button.
* You can ignore some chrome warnings for now.

***

## Making changes

So you want to make some changes to the application. Again, we recommend taking a look at the [Batarangle Architecture](https://github.com/rangle/batarangle/wiki/Batarangle-Architecture) before trying to make changes to the app, as it will give you a better idea of where to find things.

### Front-End

So you want to develop on the front-end (make some logic or visual changes to the extension). This is a self contained Angular2 app running as an extension, so getting acquainted with [Angular2](https://angular.io/) is a good idea. We are using a [Flux](https://facebook.github.io/flux/) style application architecture with the help of [RxJS](https://github.com/Reactive-Extensions/RxJS).

_frontend structure overview_
* Actions
  * example-actions
* Components
  * example-component
    * example-controller
    * example-template
* Stores
  * example-store

#### Components

The extension is separated into various components, which can be found in **batarangle/frontend/components**. If you want to make changes to specific parts of the application, you have to figure out what component they belong to. 

**Controllers**

Each of these components will have their **.ts** file containing the component class and Angular 2 decorators (like @Component or @View). If you want to modify any logic that deals with interaction with the component, this is most likely where you would find it. Most of the logic, constructor, dependencies and related actions are placed within the component class. Any necessary actions, stores or other classes can be imported into the file.

**Templates**

If you want to modify the front-end extension or the application's styles, this is where you would do it.
If the inline HTML from @View in the controller is too large (or simply due to preference), you can move the templates to their own file within the component.

#### Actions

Flux defines an action as a _method exposed by the dispatcher that allows us to trigger a dispatch to the stores, and to include a payload of data_. There is a place where application actions are defined in various lists, due to separation of concerns (e.g. user and backend actions). These are meant to be imported into controllers to take care of any actions that specific component might want to accomplish (especially those using the Rx dispatcher).

#### Stores

_Stores contain the application state and logic._

They are meant to manage the application state, as opposed to simply keeping a record of data, or managing collections of data. Similar to the model in traditional MVC, stores manage the state for a particular domain within the application, meaning they are associated with keeping, storing, and sending of that particular domain's data.

***

## Issues

### Known Issues

We are using GitHub Issues for our public bugs. We will keep track on this and will to make it clear when we have an internal fix in progress. Before filing a new task, try to make sure your problem doesn't already exist. 

We are using [ZenHub](https://www.zenhub.io/) to manage our sprints and milestones. Add it to your GitHub account to see what is in the current sprint/milestone.

### Reporting Issues

The best way to get a bug fixed is to provide a test case with either one of the example apps bundled in the repo, or by making your own Angular 2.0 application illustrating the reduced use case.
