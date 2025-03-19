This is a work in progress.

## Style guide

Follow the [Google Developer Documentation Style Guide](https://developers.google.com/style).

## Variables

You can use the following variables in the Dart documentation.

| Variable | Result
| -------- | ------- |
| `{{site.dart_api}}`  | `https://api.dartlang.org` |
| `{{site.data.pkg-vers.SDK.channel}}` | `stable` or `dev` |

## Semantic line breaks

See [Semantic line breaks (<=80 chars)](https://github.com/dart-lang/site-shared/blob/main/doc/writing-for-dart-and-flutter-websites.md#semantic-line-breaks).

## Links

See [URLs](https://github.com/dart-lang/site-shared/blob/main/doc/writing-for-dart-and-flutter-websites.md#urls)

## Code excerpts

See [Code excerpts README](https://github.com/dart-lang/site-shared/blob/main/pkgs/excerpter/README.md)

## Code samples

See [Code](https://github.com/dart-lang/site-shared/blob/main/doc/writing-for-dart-and-flutter-websites.md#code)

## Markdown and HTML

See [Markdown and HTML](https://github.com/dart-lang/site-shared/blob/main/doc/writing-for-dart-and-flutter-websites.md#markdown-and-html)

## Page metadata

<pre>
---
title: Dart SDK Archive
short-title: Archive # Optional
description: Download a specific version of the Dart SDK.
image: 'https://dart.dev/path/to/sharing/image.png' # Optional
js: # Optional
- url: /tools/sdk/archive/out/web/download_archive.dart.js
  defer: true
[...]
---
</pre>

See [Top matter (YAML)](https://github.com/dart-lang/site-shared/blob/main/doc/writing-for-dart-and-flutter-websites.md#top-matter-yaml)

## Notes

<pre>
:::note
Note text goes here.
:::
</pre>

See [Asides (notes, tips, warnings, ...)](https://github.com/dart-lang/site-shared/blob/main/doc/writing-for-dart-and-flutter-websites.md#asides)

## Tips

<pre>
:::tip
Tip text goes here.
:::
</pre>

See [Asides (notes, tips, warnings, ...)](https://github.com/dart-lang/site-shared/blob/main/doc/writing-for-dart-and-flutter-websites.md#asides)

## Warnings

<pre>
:::warning
Warning text goes here.
:::
</pre>

See [Asides (notes, tips, warnings, ...)](https://github.com/dart-lang/site-shared/blob/main/doc/writing-for-dart-and-flutter-websites.md#asides)

## Tabs

<pre>
{% tabs "device-type-tabs" %}

{% tab "Android" %}

Android content here.

{% endtab %}

{% tab "iOS" %}

iOS content here.

{% endtab %}

{% endtabs %}
</pre>

## Display file name above code sample

<pre>
```kotlin title="MainActivity.kt"
put code here
```
</pre>

## Display code results

Code results should be styled with the `plaintext` keyword.

<pre>
```plaintext
i = 1, j = 1
i = 1, j = 2
i = 1, j = 3
i = 2, j = 1
i = 2, j = 2
outerLoop exited
```
</pre>
