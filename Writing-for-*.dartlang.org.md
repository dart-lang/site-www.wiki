The site uses Markdown (or HTML, if necessary)
with some special additions:

* [Top matter (YAML)](#top-matter-yaml)
* [Images](#images)
* ...

[PENDING: link to [Gotchas](#gotchas) and
[rules of thumb](#rules-of-thumb). Add more stuff.]

For commands to use, see the [README](https://github.com/dart-lang/site-www#the-dart-language-site-wwwdartlangorg).

## Suggested workflow

Open **two** terminals. In the first one, go to the project directory and run:

```
$ jekyll build --watch
```

Jekyll will watch your changes and rebuild as needed but won't try to serve the site on localhost. In the second terminal, go to the project directory and run:

```
$ firebase serve --port 4000
```

Since we host on Firebase, this makes sure everything works as
closely to production as possible. Firebase hosting behaves very
differently from Jekyll's WEBrick server, and our redirects in
`firebase.json` obviously only work with Firebase.

## Gotchas

* index.html & index.md pages MUST have absolute links, not relative links.
  This is because we avoid "/" at the end of URLs.
  Relative links would go one directory too high.

* If you want italics, use &lt;em&gt;. The i-tag is used for icon fonts, such as
  font-awesome.

* **Don't edit redirects in firebase.json.**
  [Filip](https://github.com/filiph) generates the redirects from a spreadsheet.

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

The **description:** tag _should_ replace the default sharing text
(what you see on Twitter, Facebook, G+), but doesn't seem to.

Add an **image:** tag to replace the default sharing image. For example:

```
image: https://www.dartlang.org/samples/images/frontpage-sample.png
```
If a file contained obsolete content, but we aren't ready to remove
it entirely, watermark the page using **obsolete: true**.

There are other YAML fields used by specific collections, such
as **nextpage:**, **prevpage:**, **written:**, **updated:**,
and **category**.

## Images

Use zopfli to compress PNGs.

`brew install zopfli`

Then run it as described in https://ariya.io/2016/06/using-zopfli-to-optimize-png-images.
