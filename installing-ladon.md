## Install

This is simple to do.

1. Install Ruby 2.1+; [RVM](https://rvm.io/rvm/install) is a good tool for the unfamiliar.
  - **Windows Note:** to install RVM, you have to do nonsense with Cygwin. Consider using [RubyInstaller](http://rubyinstaller.org/downloads/) instead; make sure you install using a 2.1+ version!
2. Run: `gem install -s http://rubygems.athenahealth.com ladon --prerelease -v "1.0.0.rc.4"`

## Validating an Install

 To confirm you've successfully installed Ladon:

1. start a Ruby interpreter: `irb`
2. In your `irb` session, run: `require 'ladon'`
3. You should see `irb` return `true` for that require commands, which means the require was successful
4. Type `Ladon::Version::STRING` and confirm that a valid-looking semantic version number is returned and printed to your terminal.

If step 4 works, you're ready to go!

---------------------------------------

**Next:** [read the design overview](design-overview). *Feeling bold?* Skip to the ["writing Ladon" overview](writing-ladon). 