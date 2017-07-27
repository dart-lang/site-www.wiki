This page has information and links that might come in handy as you develop content for this site.

Other resources:

* [Google Developer Documentation Style Guide](https://developers.google.com/style/)
* [README](https://github.com/dart-lang/site-www#the-dart-language-site-wwwdartlangorg)
  (has build instructions for this site)


## Site-specific info

You can use ordinary Markdown (or HTML, if necessary) on this site. To test your markdown, you can either build the site or paste the code into Markdown previewer such as https://dart-lang.github.io/markdown/. Some special rules for this site:

* Don't put "/" or ".html" at the end of URLs referring to pages on this site. Examples: <br>
  * **Use `/guides/get-started`** _(not `/guides/get-started.html` or `/guides/get-started/` or `https://www.dartlang.org/guides/get-started.html`)._
  * **Use `/guides`** _(not `/guides/` or `/guides/index.html` or `https://www.dartlang.org/guides/`)._

* In `index.html` & `index.md` pages, use absolute links, not relative links. <br>
  This is a side effect of avoiding "/" at the end of URLs:
  relative links would go one directory too high.

* If you want italics, use `<em>`. <br>
  The i-tag is used for icon fonts, such as font-awesome.


## Rules of thumb

* Keep code valid and foolproof. People love to copy-paste code.
  * Avoid giving bad examples, whenever possible.
  * If you need to give bad examples,
    make it impossible to mistake them for good ones.
    (See [Effective Dart: Usage](https://www.dartlang.org/guides/language/effective-dart/usage) for a nice scheme.)

* Make sure that API doc links don't have the version embedded (unless you really want that).
  * For example, don't link to
    [https://api.dartlang.org/1.12.2/dart-core/Object-class.html](https://api.dartlang.org/1.12.2/dart-core/Object-class.html).
    Instead, change the version string to either **stable** or **dev**:
      * [https://api.dartlang.org/stable/dart-core/Object-class.html](https://api.dartlang.org/stable/dart-core/Object-class.html)
      * [https://api.dartlang.org/dev/dart-core/Object-class.html](https://api.dartlang.org/dev/dart-core/Object-class.html)

## Top matter (YAML)

At the top of every page is a bunch of YAML.

Here's a typical example:

```
---
layout: default
title: Performance
description: "Track the performance of your Dart code using benchmarks."
permalink: /performance
---
```

Here's a bigger example:

```
---
layout: default
title: "Install Dart"
description: "The bundles that support the Dart language."
permalink: /install
toc: false

js:
- url: archive/assets/install.js
  defer: true
---
```

The **permalink:** tag is not required for non-index files
inside of collections, such as articles, tutorials, codelabs, and guides.
The permalink is required for all other files and all index files.

The **permalink:** tag must not end with a `/`.
It's `/install`, not `/install/`.

Use **toc: false** to remove a TOC from a page that would ordinarily have one.
Use the value **true** to do the opposite.

The **description:** tag replaces the default sharing text
(what you see on Twitter, Facebook, G+), but doesn't seem to.

Add an **image:** tag to replace the default sharing image. For example:

```
image: https://www.dartlang.org/samples/images/frontpage-sample.png
```

[TODO: Check what the path should be. Changes made in [dart-lang/site-webdev#799](https://github.com/dart-lang/site-webdev/pull/799) use a relative path. We don't have any page-specific images in this site, but [#319](https://github.com/dart-lang/site-www/pull/319) is the corresponding PR.]

If a file contains obsolete content, but we aren't ready to remove
it entirely, watermark the page using **obsolete: true**.

There are other YAML fields used by specific collections, such
as **nextpage:**, **prevpage:**, **written:**, **updated:**,
and **category**.


## Images

Use zopfli to compress PNGs.

`brew install zopfli`

Then run it as described in https://ariya.io/2016/06/using-zopfli-to-optimize-png-images.
