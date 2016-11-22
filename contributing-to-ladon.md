# Contributing to Ladon

## Prerequisites
1. Learn Ruby
2. Read the [Ruby Style Guide](https://github.com/bbatsov/ruby-style-guide)
3. Grok [Semantic Versioning](http://semver.org/)

## Contributing

Direct access to the Ladon repository **is** restricted, but that doesn't mean we don't want you to contribute! 

If you want to make changes to Ladon, please follow [the GitHub Flow](https://guides.github.com/introduction/flow/), using a [Fork and Pull](http://stackoverflow.com/a/11582996) strategy.

## Contribution Requirements

- Must follow semantic versioning policy
- Code must be clean of Rubocop violations
  - From your Ladon clone directory, run `rake rubocop` to see current violations
- New code must be accompanied by passing test spec(s)
  - Must not cause any unintentional regressions
  - From your Ladon clone directory, run `rake spec` to run all Ladon test specs