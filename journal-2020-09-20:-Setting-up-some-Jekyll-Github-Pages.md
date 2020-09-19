I bit the bullet; things are working, albeit with many many footnotes everywhere. See the site [live](https://easoncxz.github.io/twitanalysis/):

[
![image](https://user-images.githubusercontent.com/1837369/93667669-cd74ff00-fadb-11ea-9773-752818711927.png)
](https://easoncxz.github.io/twitanalysis/)

# Development commands

```
$ ./activate.sh

(.gems) $ bundle
... installing Gems ...

(.gems) $ bundle exec jekyll serve --source docs
... serving and watching ...
```

# Jekyll caveats

## Versions matter!

Especially when it comes to `{{ site.baseurl }}`: there is a breaking change in `v4.0`:

> Since Jekyll 4.0 , you don’t need to prepend `link` and `post_url` tags with `site.baseurl`.

![image](https://user-images.githubusercontent.com/1837369/93667727-30669600-fadc-11ea-95f1-84ef5ade2cdb.png)

Source: reference doc on [Liquid > Tags § Links](https://jekyllrb.com/docs/liquid/tags/#links).

However!! Note that Github is still running Jekyll 3.6:

- <https://pages.github.com/versions/>

## Config-changes are not watched!

Even running with watch-mode `jekyll serve`, changes to the config file, namely `docs/_config.yml`, are not reloaded unless the `jekyll serve` process is killed and restarted.