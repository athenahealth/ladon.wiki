# Ladon - A Software Construction, Automation, and Reliability Framework

[![build status](https://gitlab.athenahealth.com/ladon/ladon/badges/master/build.svg)](https://gitlab.athenahealth.com/ladon/ladon/commits/master) [![coverage report](https://gitlab.athenahealth.com/ladon/ladon/badges/master/coverage.svg)](https://gitlab.athenahealth.com/ladon/ladon/commits/master)

The Ladon framework provides tools for **modeling** how to use software systems. When you build a Ladon **model** for some piece of software, you are creating an authoritative knowledge base that documents what the software is designed to do, as well as when and how it can do those things. Each model created this way can facilitate interaction with instances of the software it models.

Since these models have that power, it means that they can be a basis for automating that software. For this reason, Ladon also exposes tools for **automating** software through these models. The automations you write in Ladon have access to essential built-in tools for recording empirical observations during execution. 

## Table of Contents

1. [Understanding Ladon](understanding-ladon) - Describes the Ladon philosophy and the mission behind Ladon.
2. [Installing Ladon](installing-ladon) - Describes how to install the Ladon framework.
3. [Writing Ladon](writing-ladon) - Describes how to write Ladon models and automations.
4. [Running Ladon](running-ladon) - Describes how to run Ladon automations to exercise your software.
5. [Contributing to Ladon](contributing-to-ladon) - Describes the project itself from a core development perspective. Contributions welcome!

**Note:** every `Table of Contents` you encounter on this wiki is also a suggestion of the order in which you should read the sections to which they link. ;)

###  Repository Structure
  
   - `bin/`: Contains useful executables that are installed onto your path when installing the Ladon framework gem.
   - `lib/`: Contains the Ladon framework source code.
   - `spec/`: RSpec BDD-style test implementations for the Ladon framework `lib/` code.
   - `README.md`: The project's README, you rascal. You knew that.
   - `LICENSE.txt`: Authoritative licensing details. 
   - `CHANGELOG`: Per-version framework revision log.
   - `CONTRIBUTING.md`: Specifies the requirements for contributing to the Ladon framework. See the "Contributing to Ladon" section above for complete details.

### Credits

Ladon was architected and implemented at **athenahealth** by [Snow](https://github.com/imjonsnooow).

### License

See [LICENSE.txt](LICENSE.txt) for authoritative licensing details.   