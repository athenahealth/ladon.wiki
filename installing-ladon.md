# Ladon Installation Guide

TODO: update when Ladon is available as a public Ruby gem. Once Ladon is open sourced, installation will be simple: `gem install ladon` command.

Until then, you will have to clone this repo and build/install the gem manually. This is simple to do:

1. Install Ruby 2.1+
2. Clone this repository and `cd` into your checkout directory
4. **Build** the Ladon gem: `gem build ladon.gemspec`
5. **Install** the built Ladon gem: `gem install ladon-1.0.0.gem`

To confirm you've successfully installed Ladon:

1. start a Ruby interpreter: `irb`
2. In your `irb` session, run: `require 'ladon'`
3. You should see `irb` return `true` for that require commands, which means the require was successful
4. Type `Ladon::Version::STRING` and confirm that a valid-looking semantic version number is returned and printed to your terminal.

If step 4 works, you're ready to go!