This is a guide for the Dart team members who maintain `dart-lang/site-www`.

## The team

If you need someone on the Dart team to review your work, start with the core team members of `dart-lang/site-www`:

| Writers | Specialty | Notes |
|---|---|---|
| [@antfitch](https://github.com/antfitch) | editor, content strategy | If you've changed any content, add [@antfitch](https://github.com/antfitch) to your PRs as a reviewer.
| [@lamek](https://github.com/lamek) | getting started experience | Working with the team part-time to help us create a great getting started experience. If you have any wishes and dreams for newbie developer documentation, talk to [@lamek](https://github.com/lamek).

| Engineers | Specialty | Notes |
|---|---|---|
| [@parlough](https://github.com/parlough) | technical evangelist | If you've changed or added content that needs to be reviewed for technical accuracy, add [@parlough](https://github.com/parlough) to your PR as a reviewer.
| [@ericwindmill](https://github.com/ericwindmill) | getting started experience | Working with the team to code up a great getting started experience. If you have any wishes and dreams for newbie developer documentation, talk to [@ericwindmill](https://github.com/ericwindmill).
| [@munificent](https://github.com/munificent) | effective dart | Add [@munificent](https://github.com/munificent) to any PRs that involve changes to Effective Dart.

## Onboarding

If you have joined the `dart-lang/site-www` core team, create a copy of the onboarding guide and use it onboard with us!

**[Onboarding guide for dart-lang/site-www team members](https://docs.google.com/document/d/1P-DmSz9BSumsqtv7qyvi-YICh0I_MD4Q-V7467syD0I/edit?usp=sharing)**

If you have any questions about this guide, chat with [@lamek](https://github.com/lamek).

## Dart SDK release process

### Make these updates

* Update the [Dart blog](https://medium.com/dartlang).

* Update the [What's new](https://dart.dev/guides/whats-new) page.

* Update the [Language evolution](https://dart.dev/guides/language/evolution) page.

* Update the [Breaking changes](https://dart.dev/resources/breaking-changes) page.
  For an example, see [PR 6605](https://github.com/dart-lang/site-www/pull/6605).

* Update the Dart version number in the `pubspec.yaml` files.
  For an example, see [PR 6609](https://github.com/dart-lang/site-www/pull/6609/files).

* Update the [lints](#update-lints).
  For an example, see [PR 6608](https://github.com/dart-lang/site-www/pull/6608).

* Update the [dignostics](#update-diagnostics).
  For an example, see [PR 6601](https://github.com/dart-lang/site-www/pull/6601).

* Add a banner to point to the release announcement.
  For an example, see [PR #1234](https://github.com/dart-lang/site-www/pull/1234).

* Update the [Wikipedia page](update-wikipedia) to display the new release number.

* If doc changes have occurred, update text and examples to reflect the new release.

The following steps seem to be obsolete or have changed:

* [seems obsolete] Once the stable build is uploaded, 
  update the checksum values in the Dockerfile following the
  [Dart SDK and Node PPA Checksum values instructions](https://github.com/dart-lang/site-www#dart-sdk-and-node-ppa-checksum-values).

* [seems obsolete] Update the SDK version in [src/_data/pkg-vers.json](https://github.com/dart-lang/site-www/blob/master/src/_data/pkg-vers.json).
  The SDK version is visible in https://dart.dev/tools/sdk and used in links to API docs
  (via `{{site.data.pkg-vers.SDK.channel}}`.
  For an example,
  see [PR #2462](https://github.com/dart-lang/site-www/pull/2462).

### Don't make these updates

* The SDK version used by repo tools.
  This is controlled by the topmost `pubspec.yaml`. Unless you're updating the tools,
  there's no need to update this.

### Update Dart blog

* Review the Dart SDK [CHANGELOG](https://github.com/dart-lang/sdk/blob/main/CHANGELOG.md). 

### Update lints

Update the lints using the following commands:
  
  ```
  $ ./dash_site generate-lints
  ```

### Update diagnostics

Update the diagnostics using the following commands:
  
  ```
  $ ./dash_site generate-diagnostics
  ```

### Test a proposed SDK release

1. Verify you have updated the checksums as outlined in the
   [Dart SDK and Node PPA Checksum values instructions](https://github.com/dart-lang/site-www#dart-sdk-and-node-ppa-checksum-values).
2. From the root directory, run the build with tests:

   ```bash
   $ make test
   ```

### Update Wikipedia

Here's how to update the stable release info in the [Dart Wikipedia page](https://en.wikipedia.org/wiki/Dart_(programming_language)):

1. In the box at the right of the page, click the pencil next to the **Stable release** number.
1. Scroll to the bottom of the **software version identifier** section, and click **+ add value**.  
   If it tells you to log into Wikidata, you can do that at the top of the page.
1. In the text field that comes up, enter the release number.  
   Example: `2.16.0`
1. Click **+ add qualifier**, choose **publication date**, and add the date.  
   Example: `3 February 2022`
1. Click **+ add reference**, choose **reference URL**, and set it to the URL of to the tagged release.  
   Example: https://github.com/dart-lang/sdk/releases/tag/2.16.0
1. Now make the new release be displayed:
   1. To the left of the release number is an icon like a tiny scrollbar. Click the top triangle to select it.
   1. In the icon to the left of the previous release number, click the circle to select it.

_Note: Some releases (2.13.3, for example), have more fields in the reference, such as retrieved, title, & publication date. I don’t know whether these matter._

History of version updates: https://www.wikidata.org/w/index.php?title=Q406009&action=history 


## Release process notes (WIP)

This guide describes the Dart release process for technical writers. 
A minor release happens approximately every 3-4 months. 
This process needs to start at the beginning of the "release cycle" (release date to release date), and spans the entire cycle.

In summary, the release process involves:
* setting up the repo for incoming release work,
* gathering developments going into the release, 
* tracking the developments relevant to documentation, 
* studying development artifacts to... 
  * evaluate their relevance to documentation, and 
  * determine what documentation work they necessitate, 
* executing that documentation work, 
* preparing the site updates for when the version releases.  


### Prerequisites

* Set up local repo to work in : [Dart - Getting Started](https://github.com/dart-lang/site-www#getting-started)

### Branch strategy (prepare) 
_Current strategy, under evaluation_

Release docs work can not go live on dart.dev until the actual release day.
For this reason, we create a target version branch in the repo to point all release PRs to over the course of the release cycle.
This way, we can close PRs as they finish so they don't crowd the repo's open PRs table.
The version branch gets merged into `main` on release day.

1. Once the first beta for the upcoming release is made...
    * Create the new branch:
      * Branch from `main`
      * Version branch name should be `vX.X` (e.g. `v2.19`)

2. To enable testing and staging for the upcoming release...
    * Update the action files and Dockerfile to accommodate the dev branch.
      * See [this commit](https://github.com/dart-lang/site-www/pull/4566/commits/8da7ed5d8a83025c2a1c4fdce715647e321f9dc4) for files and lines to update
  
3. Open a draft [Tracking] PR with the changes from step 2 targeting `main`
    * This is where commit history of the doc PRs targeting the version branch can be interactively rebased (right before the merge into `main`)  
    * This step is in trial, and a precaution in case it becomes necessary. It might be possible to just squash the commit history before merging into `main` at the end.

4. (Optional / Recommended) Have a separate local repo for all the Dart 3 work that will be targeting the version branch
    * Otherwise, switching between the version branch and `main` will require a [`make setup`](https://github.com/dart-lang/site-www#setting-up-your-local-environment-and-serve-changes) every time. 


### Gather release developments

Dart is made up of multiple teams, and a release is the culmination of work from all of them. 
Dart teams track and document their work differently, so it's important to know where to look for release developments.

(TODO): ("Dart teams" summary page, write about what the teams do, how to navigate their work, etc)

1. The change log
  
    The change log is the most complete resource for tracking developments going into a release.
    The only issues with using it as a resource are:
    
    
### Track release developments

As you gather release developments, it's important to keep track of what you find so you can return to them later on for closer evaluation. 
Keeping track also makes it easier to verify coverage with PMs.

The best way to do this is to create a GitHub Project. 
It gives you a single source to share and reference. 
This is very valuable for verifying coverage with PMs.
You can all look at the project and say "This is what I've found for developments; is anything missing?; are any of these completely irrelevant to documentation?" *
It's also beneficial because it allows engineers to add their own work to the project (TODO: have to actually inform engineers that they can do this and let them know how)

*Be careful with this question. The only things that are truly irrelevant are performance enhancements, tests, and maybe diagnostics because that team handles their own documentation.  

#### GitHub Project for release docs

TBD

### Investigate and evaluate release developments

TBD

### Branch strategy (end of cycle)

TBD

### Write and PRs

Technical aspects of writing and PRs:
branch, update w/main, submodules, use vs code, etc.
code excerpts, changing you dart channel to dev








# Final updates

Blog

What's new

Language Evolution

Wikipedia 

Banner

Language feature specification and proposal link updates