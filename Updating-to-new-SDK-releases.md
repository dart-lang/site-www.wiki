This page covers the procedures you might not remember to do when a new Dart SDK comes out. 

## What (not) to do

Obviously, you might to need to update text and examples to reflect the new release.
Here's what else you might _also_ want to do:

* Before the SDK is updated, consider testing the proposed release against the site's source code. This is easy to do on Travis, and just a bit harder to do locally. Instructions are in the next section.

* After the SDK is updated, consider doing the following:

  * Add a banner to point to the release announcement.  
    For an example of adding the banner, see [PR #1234](https://github.com/dart-lang/site-www/pull/1234).
  * Update the SDK version in [src/_data/pkg-vers.json](https://github.com/dart-lang/site-www/blob/master/src/_data/pkg-vers.json).
    The SDK version is visible in https://dart.dev/tools/sdk and used in links to API docs
    (via `{{site.data.pkg-vers.SDK.channel}}`.
    For an example,
    see [PR #2462](https://github.com/dart-lang/site-www/pull/2462).
  * If necessary, update the min SDK in examples' pubspec.yaml files.
    You don't need to update the SDK constraint every time, but if you (for example)
    used a `-dev` modifier to make the build work,
    then you should instead specify the stable release.  
    Here's one way to find SDK constraints: `fgrep -R "sdk:" examples | grep pubspec.yaml` 
  * If the dev channel is lagging the stable channel and that causes test failures,
    **temporarily** update `.travis.yml` to not test the dev channel.
    If you do this, file a bug to remind yourself to restore dev channel tests.
    For an example, see [this commit](https://github.com/dart-lang/site-www/commit/d458def810fcc57c0577c524baeb0ec22c2b68fd#diff-354f30a63fb0907d4ad57269548329e3).

* Consider NOT updating the following:
  * The SDK version used by repo tools.  
    This is controlled by the topmost `pubspec.yaml`. Unless you're updating the tools,
    there's no need to update this.

## Testing a proposed SDK release

The `.travis.yml` file determines which SDK releases Travis uses to test source code.

Create a PR that changes the `dart` line in `.travis.yml` to include the new release. For example, to test the proposed 2.1.0 release, which lives under http://gsdview.appspot.com/dart-archive/channels/stable/raw/2.1.0/sdk/, change `dev` to `stable/raw/2.1.0`:

```diff
- dart: [stable, dev]
+ dart: [stable, stable/raw/2.1.0]
```

You could add additional releases, if you like: `[stable, dev, stable/raw/2.1.0]`

After you've uploaded that change and created the PR, Travis tests it.
For an example, see [PR #1227](https://github.com/dart-lang/site-www/pull/1227).

If you find any issues, download the release locally and fix the issues. Then retest using the same commands Travis uses (which you can find in `.travis.yml`).