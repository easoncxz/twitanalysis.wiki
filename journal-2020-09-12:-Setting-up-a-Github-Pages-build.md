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