If something looks weird in your local build, try regenerating a completely clean version of the site.

```
rm -Rf ./_site/* ./src/.jekyll*
jekyll build
```

If Travis builds are failing for a non-obvious reason, try deleting the repo caches:

1. Go to https://travis-ci.org/dart-lang/site-www/caches. (You can also get to that page using the menu at **More options > Caches**.)
2. Click **Delete all repository caches.**