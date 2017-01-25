# Ladon Installation Guide

This is a guide on how to install the Ladon framework.

## Install

This is simple to do.

1. Install Ruby 2.1+; [RVM](https://rvm.io/rvm/install) is a good tool for the unfamiliar.
2. Run: `gem install -s http://rubygems.athenahealth.com ladon --prerelease -v "1.0.0.rc.2"`

## Validating an Install

 To confirm you've successfully installed Ladon:

1. start a Ruby interpreter: `irb`
2. In your `irb` session, run: `require 'ladon'`
3. You should see `irb` return `true` for that require commands, which means the require was successful
4. Type `Ladon::Version::STRING` and confirm that a valid-looking semantic version number is returned and printed to your terminal.

If step 4 works, you're ready to go!

---------------------------------------

**Next:** [Writing Ladon](writing-ladon) 