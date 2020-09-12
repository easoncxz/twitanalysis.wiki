This means I need to use Jekyll, which means I need to use Ruby.  I already have `rbenv` in regular use, so how bad could it be? As it turns out: it could be pretty bad.

# Locking a project-local Ruby and set of Gems

Like Python's virtualenv, NodeJS's `node_modules/`, or Haskell Stack or Cabal v2-build.

I want to lock-down my dependencies, project-locally, get it right, and never worry about it only if and only when I want to. I don't want to be spending lots of time updating broken Gem dependencies when I'm actually writing TypeScript most of the time.

It turns out, `gem install` by default installs to a OS-user-global Gem store:

```
$ which ruby
/Users/eason/.rbenv/shims/ruby

$ rbenv which ruby
/Users/eason/.rbenv/versions/2.6.6/bin/ruby

$ rbenv which gem
/Users/eason/.rbenv/versions/2.6.6/bin/gem

$ gem env
RubyGems Environment:
  - RUBYGEMS VERSION: 3.0.3
  - RUBY VERSION: 2.6.6 (2020-03-31 patchlevel 146) [x86_64-darwin17]
  - INSTALLATION DIRECTORY: /Users/eason/.rbenv/versions/2.6.6/lib/ruby/gems/2.6.0
  - USER INSTALLATION DIRECTORY: /Users/eason/.gem/ruby/2.6.0
  - RUBY EXECUTABLE: /Users/eason/.rbenv/versions/2.6.6/bin/ruby
  - GIT EXECUTABLE: /usr/local/bin/git
  - EXECUTABLE DIRECTORY: /Users/eason/.rbenv/versions/2.6.6/bin
  - SPEC CACHE DIRECTORY: /Users/eason/.gem/specs
  - SYSTEM CONFIGURATION DIRECTORY: /Users/eason/.rbenv/versions/2.6.6/etc
  - RUBYGEMS PLATFORMS:
    - ruby
    - x86_64-darwin-17
  - GEM PATHS:
     - /Users/eason/.rbenv/versions/2.6.6/lib/ruby/gems/2.6.0
     - /Users/eason/.gem/ruby/2.6.0
  - GEM CONFIGURATION:
     - :update_sources => true
     - :verbose => true
     - :backtrace => false
     - :bulk_threshold => 1000
  - REMOTE SOURCES:
     - https://rubygems.org/
  - SHELL PATH:
     - /Users/eason/.rbenv/versions/2.6.6/bin
     - /usr/local/Cellar/rbenv/1.1.2/libexec
     - /Users/eason/.sdkman/candidates/java/current/bin
     - /Users/eason/.sdkman/candidates/gradle/current/bin
     - /Users/eason/.local/bin
     - /Users/eason/.nodenv/shims
     - /Users/eason/.nodenv/bin
     - /Users/eason/.nix-profile/bin
     - /Users/eason/.rbenv/shims
     - /usr/local/bin
     - /usr/bin
     - /bin
     - /usr/sbin
     - /sbin
     - /usr/texbin
     - /opt/X11/bin
```

([This StackOverflow answer](https://stackoverflow.com/a/5056524) introduced me to `gem env`.)

Notice that the `GEM PATHS:` section does not have any components specific to the project-directory (in this case, a hypothetical `pg/` directory). In shorter form:

```
$ gem env gempath
/Users/eason/.gem/ruby/2.6.0:/Users/eason/.rbenv/versions/2.6.6/lib/ruby/gems/2.6.0
```

Looks like this behaviour is controllable via the `GEM_HOME` and `GEM_PATH` environment variables:

```
$ GEM_HOME=foobar/ gem env gempath
/Users/eason/.gem/ruby/2.6.0:/Users/eason/.rbenv/versions/2.6.6/lib/ruby/gems/2.6.0:foobar/

$ GEM_HOME=foobar gem env gempath
/Users/eason/.gem/ruby/2.6.0:/Users/eason/.rbenv/versions/2.6.6/lib/ruby/gems/2.6.0:foobar

$ GEM_PATH=foobar gem env gempath
foobar:/Users/eason/.rbenv/versions/2.6.6/lib/ruby/gems/2.6.0

$ GEM_HOME=foobar GEM_PATH=foobar gem env gempath
foobar
```

When I tried `gem list` in various places, I always see a _huge long list_ of gems, possibly related to when I was working on [`homebrew-automation`](https://github.com/easoncxz/homebrew-automation). I don't want these global Gems to be visible from my project, so that my project will "work" anywhere, even if I clone the repo on another machine.

These pages guided me about "gem path":

- [[StackOverflow] How to delete a Gem path?](https://stackoverflow.com/questions/2975206/how-to-delete-a-gem-path)
- [[ruby-forum] Gem Path remove](https://www.ruby-forum.com/t/gem-path-remove/184489)

# RubyGems in Python virtualenv ???

I found these pages:

- [(blogpost) Ruby virtualenvs](https://blog.jez.io/ruby-virtualenvs/)
- [(gist) uninstalling all Gems across all rbenv Rubies](https://gist.github.com/IanVaughan/2902499)

It gave me the inspiration, but Python virtualenv is really overkill when all I wanted was a few environment variables to be set.

I look to the idea of `.env` files for inspiration next.

- [Parse a Docker-flavoured `.env` file using Bash](https://gist.github.com/judy2k/7656bfe3b322d669ef75364a46327836)

To make things nicer, also this one:

- [PS1, PS2, PS3, PS4 in Bash](https://www.thegeekstuff.com/2008/09/bash-shell-take-control-of-ps1-ps2-ps3-ps4-and-prompt_command/)
- Also about PS0 on the Bash official manual: [§6.3.3 Interactive Shell Behavior](https://www.gnu.org/software/bash/manual/html_node/Interactive-Shell-Behavior.html)

# Just an `activate.sh` script

Coincidentally, I also found this old 2012 article about how Python virtualenv's `bin/activate` script is "doing it wrong":

- https://datagrok.org/python/activate/

Which gave the better idea: just use an `activate` script like this:

```bash
#!/usr/bin/env bash

# https://blog.jez.io/ruby-virtualenvs/
export GEM_HOME=.gems
export GEM_PATH=

# For a .env file oneline-interpreter in Bash:
# https://gist.github.com/judy2k/7656bfe3b322d669ef75364a46327836

# For a better `activate` scripts: (from 2012)
# https://datagrok.org/python/activate/
export VIRTUAL_GEM_ENV=activated
exec "${@:-$SHELL}"
```

Enter this virtual environment by executing the script, which launches a subshell:

```
$ ./activate.sh

(.gems) $
```

(I configured my shell to look for the `VIRTUAL_GEM_ENV` variable and display `(.gems) ` as part of the prompt if it is `activated`.)

`^D` to exit from this subshell. Here's how it looks altogether:

```
$ gem list jekyll

*** LOCAL GEMS ***


$ ./activate.sh

(.gems) $ gem list jekyll

*** LOCAL GEMS ***

jekyll (4.1.1)
jekyll-sass-converter (2.1.0)
jekyll-watch (2.2.1)

(.gems) $    # type ^D

$
```

# Trying to run the Jekyll build locally

```
$ ./activate.sh

(.gems) $ bundle install
Using public_suffix 4.0.6
Using addressable 2.7.0
...
...
Using kramdown-parser-gfm 1.1.0
Bundle complete! 3 Gemfile dependencies, 29 gems now installed.
Use `bundle info [gemname]` to see where a bundled gem is installed.

(.gems) $ bundle exec jekyll serve --source docs/
Configuration file: docs/_config.yml
            Source: docs
       Destination: /Users/eason/pg/twitanalysis/_site
 Incremental build: disabled. Enable with --incremental
      Generating...
                    done in 0.104 seconds.
 Auto-regeneration: enabled for 'docs'
    Server address: http://127.0.0.1:4000
  Server running... press ctrl-c to stop.
```

Nope, it doesn't work.

![image](https://user-images.githubusercontent.com/1837369/92990953-60d68f00-f534-11ea-8b97-4dd56115a182.png)

Not to mention that I was on the wrong version of Jekyll from what Github Pages uses (versions listed [here](https://pages.github.com/versions/)), there are also a few extra Gems I needed but didn't have:

```
# Gemfile

source "https://rubygems.org"

gem "jekyll", "~> 3.9"

gem "jekyll-theme-slate", "~> 0.1.1"

gem "kramdown-parser-gfm", "~> 1.1"
```

Also for some reason, if I didn't add in an explicit (empty) Yaml front-matter for my `docs/index.md`, my page just doesn't even get rendered through markdown-html conversion:

![image](https://user-images.githubusercontent.com/1837369/92991038-da6e7d00-f534-11ea-88f6-13b9dd5d27a5.png)

Nothing changes even if I write another `_config.yml` at the repo root, so that I wouldn't need to involved the `--source|-s` command-line option. Nope, everything still the same. The [Github Actions job for building my Github Pages site for my repo](https://github.com/easoncxz/twitanalysis/runs/1105267316) also do not list any details about the execution environment of the Jekyll process, e.g. configuration environment-variables, command-line args if any.

# I give up

It was a nice exercise in how to set up a project-local Gem environment, but this is too much. Stuff needs to work with default commands, otherwise it's impossible for me to reverse-engineer Github's configuration for running this build.

Related reading:

- Git submodules: https://git-scm.com/book/en/v2/Git-Tools-Submodules
- direnv: https://github.com/zimbatm/direnv
- `github/pages-gem`: https://github.com/github/pages-gem

# Never give up

Alas, the nice-looking `github/pages-gem` Gem does indeed do nice-looking things. I declared it as the only Gem I depended on, deleted my `.gems/` project-local Gem store and my `Gemfile.lock` and started again with this trivial Gemfile:

```ruby
source "https://rubygems.org"

gem 'github-pages', group: :jekyll_plugins
```

```
$ rm -rfv .gems
...

$ ./activate.sh

(.gems) $ gem install bundler  # it turns out I wiped out my project-local bundler too
...

(.gems) $ bundle install
...
... takes a long time, as `github/pages-gem` has lots of dependencies

(.gems) $ bundle exec jekyll serve
...
... (doesn't look right; it didn't find my `docs/_config.yml`; looks like no magic here)
^C

(.gems) $ bundle exec jekyll serve --source docs/
[0] % bundle exec jekyll s -s docs
Configuration file: docs/_config.yml
            Source: docs
       Destination: /Users/eason/pg/twitanalysis/_site
 Incremental build: disabled. Enable with --incremental
      Generating...
   GitHub Metadata: No GitHub API authentication could be found. Some fields may be missing or have incorrect data.
                    done in 4.123 seconds.
 Auto-regeneration: enabled for 'docs'
    Server address: http://127.0.0.1:4000
  Server running... press ctrl-c to stop.
```

Ah, voilà:

![image](https://user-images.githubusercontent.com/1837369/92991447-f0ca0800-f537-11ea-9edf-cc3c2c4c4dcf.png)

It's just so nice when things work. My god.

I'll think about whether I want to port my journaling from the wiki into Github Pages like so. There is so much potential issues, but at least for now, I have things working locally in a very-controlled way.

# Takeaways

### `gem` is user-global by default, and project-local by... just never

There's just nothing like Python's virtualenv for Ruby, it seems. Somebody please let me know how this can be done; otherwise Ruby is kind of bullshit. Forget about being able to build your old RubyGems projects.

Using the `GEM_HOME` and `GEM_PATH` environment variables, you can make a very crude "virtual-gem-env" kind of thing.

### `bundle exec` is like `npx` or `yarn run`

They both run the executables of project-local packages, and is hence safe from global state.

However, `bundle exec` is not smart enough like `npx` or `yarn` to know to recursively look "outwards" for the `Gemfile`. Something like this won't work:

```
$ bundle install

$ cd some-subdir/

$ bundle exec jekyll
.. ERROR! No Jekyll.
```

### `bundle add` is like `npm install --save` or `yarn add`

This installs project-local dependencies and saves a declaration entry into the dependencies file (`Gemfile` for Ruby, `package.json` for JavaScript).

### `bundle install` is like `stack build` or `npm install` or `yarn install` or `pip install -r requirements.txt`

This reads the dependency declaration and installs whichever dependent packages that are declared but not installed.

Coincidentally, `bundle` is like `yarn`: both implies the `install` subcommand.
