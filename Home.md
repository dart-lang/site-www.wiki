## Contributing :heart:

Thanks for thinking about helping with [dart.dev][www]!
You can contribute in a few ways.

* **Report an issue.** If you find an issue larger than a small
  typo, we'd love for you to report it (and fix it if you want).
  To report an issue, go to the [Report issues][] page and
  create the issue. 

* **Fix a typo.** The GitHub UI makes it easy to contribute small fixes, and
  you'll get credit for your contribution! To learn more, see
  [Fix a small issue](#fix-a-small-issue).

* **Fix a small known issue.** If you found an issue in the
  [Issues](https://github.com/dart-lang/site-www/issues)
  list and it's only going to require a few edits
  (excluding code samples) on a page, see
  [Fix a small issue](#fix-a-small-issue).

* **Fix a large known issue.** If you found an issue in the
  [Issues](https://github.com/dart-lang/site-www/issues)
  list and it's only going to require a few edits
  (excluding code samples) on a page, see
  [Fix a large issue](#fix-a-large-issue).

More info:

* To avoid wasting your time, talk with us before you make any nontrivial
  pull request. The [issue tracker][] is a good way to track your progress
  publicly, but we also use the `#hackers-devrel` channel
  [on Flutter's Discord server][].
* We use the usual [GitHub pull request][] process.
* We follow the [Google Developer Documentation Style Guide][],
  with some additional conventions that we try to document
  [in the site-shared repo][].
  In particular, we use [semantic line breaks][].

[GitHub pull request]: https://docs.github.com/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests
[Google Developer Documentation Style Guide]: https://developers.google.com/style/
[in the site-shared repo]: https://github.com/dart-lang/site-shared/blob/main/doc
[issue tracker]: https://github.com/dart-lang/site-www/issues
[on Flutter's Discord server]: https://github.com/flutter/flutter/wiki/Chat
[Report issues]: https://github.com/dart-lang/site-www/issues/new/choose
[semantic line breaks]: https://github.com/dart-lang/site-shared/blob/main/doc/writing-for-dart-and-flutter-websites.md#semantic-line-breaks
[sign the CLA]: https://developers.google.com/open-source/cla/individual
[www]: https://dart.dev

## The current team

If you need someone on the Dart team to review your work, start with the core team members:

| Writers | Specialty | Notes |
|---|---|---|
| [@antfitch](https://github.com/antfitch) | writing lead | If you've changed any content, add [@antfitch](https://github.com/antfitch) to your PRs as a reviewer.
| [@lamek](https://github.com/lamek) | getting started experience | Working with the team part-time to help us create a great getting started experience. If you have any wishes and dreams for newbie developer documentation, talk to [@lamek](https://github.com/lamek).

| Engineers | Specialty | Notes |
|---|---|---|
| [@parlough](https://github.com/parlough) | technical lead | If you've changed or added content that needs to be reviewed for technical accuracy, add [@parlough](https://github.com/parlough) to your PR as a reviewer.
| [@munificent](https://github.com/munificent) | effective dart | Add [@munificent](https://github.com/munificent) to any PRs that involve changes to Effective Dart.

## Code of conduct

We pledge to maintain an open and welcoming environment.
For details, see our [code of conduct][].

[code of conduct]: https://dart.dev/community/code-of-conduct

## Fix a small issue

If you have found a small issue, such as a typo or a
paragraph on one page that needs to be fixed, and no
code samples need to be updated, follow the steps in
this section. 

1. Click the **page icon** at the upper right of
   the page.
2. Click the **pencil icon** to start editing the
   file.
3. Update the text in the file.
4. Commit your changes to a new branch in your
   forked repository and create a **pull request.**
5. We'll review your change. If we like the change,
   we'll approve and merge it. Normally, we'll
   review your fix within one working day, and
   your fix will appear online less than an hour
   after we merge your PR.

**Note:** If this is your first contribution to
a Google project—_welcome!_—you'll need to [sign the CLA][].

## Fix a large issue

If you have an issue that you want to fix,
look for that issue in [Issues](https://github.com/dart-lang/site-www/issues)
and assign yourself to it. If the issue
doesn't exist, create a new one and then
assign yourself to it.

Next, fork the repo, make your changes,
and generate a pull request. If your change
involves code samples, adds/removes pages, or
affects navigation, make sure to
[build the site](#build-the-site) so that you
can see your changes locally. Additionally,
if you updated any code samples, you will
need to test your changes. To learn more
see the following sections.

**Note:** If this is your first contribution to
a Google project—_welcome!_—you'll need to [sign the CLA][].

### Install Dart

The latest stable release of Dart is required to build the site
and run its tooling. This can be the Dart included in the Flutter SDK.
If you don't have Dart or need to update, follow the
instructions at [Get the Dart SDK][].

If you already have Dart installed, verify it's on your path
and already the latest stable version:

```terminal
dart --version
```

### Install Node.js

The **latest** stable LTS release of Node.js is required to build the site.
If you don't have Node.js or need to update, download your
computer's corresponding version and follow the instructions
from the [Node.js download archive][].
If you prefer, you can use a version manager such as [nvm][],
and run `nvm install` from the repository's root directory.

If you already have Node installed, verify it's available on your path
and already the latest stable version _(currently `22.12` or later)_:

```terminal
node --version
```

If your version is out of date,
follow the update instructions for how you originally installed it.

[Get the Dart SDK]: https://dart.dev/get-dart
[Node.js download archive]: https://nodejs.org/en/download/
[nvm]: https://github.com/nvm-sh/nvm

### Clone repo and submodules

> [!NOTE]
> This repository has git _submodules_, which affects how you clone it.
> The GitHub documentation has general help on
> [forking][] and [cloning][] repos.

If you're not a member of the Dart organization,
we recommend you **create a fork** of this repo under your own account,
and then submit a PR from that fork.

Once you have a fork (or you're a Dart org member),
_choose one_ of the following submodule-cloning techniques:

1. Clone the repo and its submodule at the same time
   using the `--recurse-submodules` option:

   ```terminal
   git clone --recurse-submodules https://github.com/dart-lang/site-www.git
   ```

2. If you've already cloned the repo without its submodule,
   then run this command from the root of the repository:

   ```terminal
   git submodule update --init --recursive
   ```

> [!NOTE]
> At any time during development
> you can use the `git submodule` command to refresh submodules:
>
> ```terminal
> git pull && git submodule update --init --recursive
> ```

[cloning]: https://docs.github.com/repositories/creating-and-managing-repositories/cloning-a-repository
[forking]: https://docs.github.com/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo

### Preview changes locally

Before you continue setting up the site infrastructure,
verify the correct versions of Dart and Node.js are set up and available by
following the instructions in [Get the prerequisites](#get-the-prerequisites).

1. _Optional:_ After cloning the repo and its submodules,
   create a branch for your changes:

   ```terminal
   git checkout -b <BRANCH_NAME>
   ```

2. From the root directory of the repository,
   fetch the site's Dart dependencies.

   ```terminal
   dart pub get
   ```

3. Install [`pnpm`][] using your preferred [installation method][pnpm-install].
   `pnpm` is an alternative, efficient package manager for npm packages.
   If you already have `pnpm`, verify you have the latest stable version.
   We recommend using [`corepack`][] to install and manage `pnpm` versions,
   since it is bundled with most installations of Node.

   If you haven't used `corepack` before, you'll need to
   first enable it with `corepack enable`.
   Then, to install the correct `pnpm` version, from the
   root directory of the repository, run `corepack install`:

   ```terminal
   corepack enable
   corepack install
   ```

4. Once you have `pnpm` installed and setup,
   fetch the site's npm dependencies using `pnpm install`.
   We highly recommend you use `pnpm`, but you can also use `npm`.

   ```terminal
   pnpm install
   ```

5. From the root directory, run the `dash_site` tool to
   validate your setup and learn about the available commands.

   ```terminal
   ./dash_site --help
   ```

6. From the root directory, serve the site locally.

   ```terminal
   ./dash_site serve
   ```

   This command generates and serves the site on a
   local port that's printed to your terminal.

7. View your changes in the browser by navigating to <http://localhost:4000>.

   Note the port might be different if `4000` is taken.

   If you want to check the raw, generated HTML output and structure,
   view the `_site` directory in a file explorer or an IDE.

8. Make your changes to the local repo.

   The site should automatically rebuild on most changes, but if
   something doesn't update, exit the process and rerun the command.
   Improvements to this functionality are planned.
   Please open a new issue to track the issue if this occurs.

9. Commit your changes to the branch and submit your PR.

   If your change is large, or you'd like to test it,
   consider [validating your changes](#validate-your-changes).

> [!TIP]
> To find additional commands that you can run,
> run `./dash_site --help` from the repository's root directory.

[`corepack`]: https://nodejs.org/api/corepack.html
[`pnpm`]: https://pnpm.io/
[pnpm-install]: https://pnpm.io/installation

### Update code samples

If your PR changes Dart code within a page,
you'll probably need to change the code in two places:

1. In a `.md` file for the page.
2. In a `.dart` file under the `/examples` directory.

For example, say you want to change the following code in the
[Variables documentation](https://dart.dev/language/variables):

````
<?code-excerpt "misc/lib/language_tour/variables.dart (var-decl)"?>
```dart
var name = 'Bob';
```
````

Besides editing
[`/src/content/language/variables.md`][]
(which you can find by clicking the GitHub icon at the top right of the page),
you'll also need to edit the `var-decl` region of
[`/examples/misc/lib/language_tour/variables.dart`][].

If you create a PR but forget to edit the Dart file,
or if your changes don't analyze/test cleanly,
the [GitHub Actions][] CI build will fail.
Just update the PR, and GitHub Actions will run again.

A build that fails with the error
`Error: Some code excerpts needed to be updated!`
means that one or more code excerpts in the site Markdown files
aren't identical to the code regions declared
in the corresponding `.dart` files.

To resolve this error,
from the root of the `site-www` directory,
run `./dash_site refresh-excerpts`.

To learn more about creating, editing, and using code excerpts,
check out the [excerpt updater package documentation][].

[excerpt updater package documentation]: https://github.com/dart-lang/site-shared/tree/main/pkgs/excerpter#readme
[GitHub Actions]: https://docs.github.com/actions/learn-github-actions/understanding-github-actions
[`/src/content/language/variables.md`]: https://github.com/dart-lang/site-www/blob/main/src/content/language/variables.md
[`/examples/misc/lib/language_tour/variables.dart`]: https://github.com/dart-lang/site-www/blob/main/examples/misc/lib/language_tour/variables.dart

### Validate links and example code

If you've made changes to the code in the `/examples` or `/tool` directories,
commit your work, then run the following command to
verify it is up to date and matches the site standards.

```terminal
./dash_site check-all
```

If this script reports any errors or warnings,
then address those issues and rerun the command.
If you have any issues, leave a comment on your issue or pull request,
and we'll try our best to help you.
You can also chat with us on the `#hackers-devrel` channel
on the [Flutter contributors Discord][]!

[Flutter contributors Discord]: https://github.com/flutter/flutter/wiki/Chat

### [Optional] Deploy to a staging site

A site maintainer can automatically stage submitted pull requests.
If you'd like to first stage the site yourself,
you can build a full version and upload it to Firebase.

1. If you don't already have a Firebase project,

   - Navigate to the [Firebase Console](https://console.firebase.google.com)
     and create your own Firebase project (for example, `dart-dev-staging`).

   - Head back to your local terminal and verify that you're logged in.

     ```terminal
     firebase login
     ```

   - Ensure that your project exists and activate that project:

     ```terminal
     firebase projects:list
     firebase use <your-project>
     ```

2. From the root directory of the repository, build the site:

   ```terminal
   ./dash_site build
   ```

   This builds the site and copies it to your local `_site` directory.
   If that directory previously existed, it will be replaced.

3. Deploy to your activated Firebase project's default hosting site:

   ```terminal
   firebase deploy --only hosting
   ```

4. Navigate to your PR on GitHub and include the link of the staged version.
   Do consider adding a reference to the commit you staged,
   so that reviewers know if any further changes have been made.

## site-shared docs

To update site-shared docs, see the [site-shared doc pages](https://github.com/dart-lang/site-shared/tree/master/doc).