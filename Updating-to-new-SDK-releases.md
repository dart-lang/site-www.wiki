The `.travis.yml` file determines which SDK releases Travis uses to test source code.

## Testing a proposed SDK release

Create a PR that changes the `dart` line in `.travis.yml` to include the new release. For example, to test the proposed 2.1.0 release, which lives under http://gsdview.appspot.com/dart-archive/channels/stable/raw/2.1.0/sdk/, change `dev` to `stable/raw/2.1.0`:

```diff
- dart: [stable, dev]
+ dart: [stable, stable/raw/2.1.0]
```

You could add additional releases, if you like: `[stable, dev, stable/raw/2.1.0]`

After you've uploaded that change and created the PR, Travis tests it.
For an example, see [PR #1227](https://github.com/dart-lang/site-www/pull/1227).

If you find any issues, download the release locally and fix the issues. Then retest using the same commands Travis uses (which you can find in `.travis.yml`).