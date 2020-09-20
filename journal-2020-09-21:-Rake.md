Why not Rake? The Github Pages Jekyll build already has a Ruby environment set-up and locked-down, so it's trivial to just use it for Rake too:

```
$ bundle add rake
$ vim Rakefile

$ bundle exec rake
```

This should be usable as a basis for CI/CD commands, and for tying build steps from different components together. Think Haskell `stack`, TypeScript `tsc`, and `jekyll` etc, all being triggered by one build command. That feels pretty neat.