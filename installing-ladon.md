# Ladon Installation Guide

This is a guide on how to install the Ladon framework.

**Note:** Ladon will be published as a `gem` once it is publicly released. Until then, you will have to clone this repo and build/install the gem manually. 

## Manual Install

This is simple to do.

1. Install Ruby 2.1+
2. Clone this repository and `cd` into your clone directory
4. **Build** the Ladon gem: `gem build ladon.gemspec`
5. **Install** the built Ladon gem: `gem install ladon-1.0.0.gem`

## Validating an Install

 To confirm you've successfully installed Ladon:

1. start a Ruby interpreter: `irb`
2. In your `irb` session, run: `require 'ladon'`
3. You should see `irb` return `true` for that require commands, which means the require was successful
4. Type `Ladon::Version::STRING` and confirm that a valid-looking semantic version number is returned and printed to your terminal.

If step 4 works, you're ready to go!

---------------------------------------

**Next:** [Writing Ladon](writing-ladon) 