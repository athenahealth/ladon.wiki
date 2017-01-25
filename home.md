# Ladon - A Software Construction, Automation, and Reliability Framework

[![build status](https://gitlab.athenahealth.com/ladon/ladon/badges/master/build.svg)](https://gitlab.athenahealth.com/ladon/ladon/commits/master) [![coverage report](https://gitlab.athenahealth.com/ladon/ladon/badges/master/coverage.svg)](https://gitlab.athenahealth.com/ladon/ladon/commits/master)

The Ladon framework provides tools for **modeling** how to use software systems. When you build a Ladon **model** for some piece of software, you are creating an authoritative knowledge base that documents what the software is designed to do, as well as when and how it can do those things. Each model created this way can facilitate interaction with instances of the software it models.

Since these models have that power, it means that they can be a basis for automating that software. For this reason, Ladon also exposes tools for **automating** software through these models. The automations you write in Ladon have access to essential built-in tools for recording empirical observations during execution. 

## Getting Started

Ladon was designed to solve a problem, and getting the backstory may be helpful. If you want to get caught up with the theory behind Ladon before you get started, [feel free to read up on it.](understanding-ladon)

If you prefer to get up and running quickly, you can skip ahead to the [Installing Ladon](installing-ladon) documentation. Once you have Ladon installed, you can move on to the documentation on [writing](writing-ladon) and [running](running-ladon) Ladon code. 

###  Repository Structure
  
   - `bin/`: Contains useful executables that are installed onto your path when installing the Ladon framework gem.
   - `lib/`: Contains the Ladon framework source code.
   - `spec/`: RSpec BDD-style test implementations for the Ladon framework `lib/` code.
   - `README.md`: The project's README, you rascal. You knew that.
   - `LICENSE.txt`: Authoritative licensing details. 
   - `CHANGELOG`: Per-version framework revision log.
   - `CONTRIBUTING.md`: Specifies the requirements for contributing to the Ladon framework. See the "Contributing to Ladon" section above for complete details.

### Contributing

Want to work on Ladon? Contributions are welcome! Just remember to [follow the guidelines!](contributing-to-ladon)

### Credits

Ladon was architected and implemented at **athenahealth** by [Snow](https://github.com/imjonsnooow).

### License

See [LICENSE.txt](LICENSE.txt) for authoritative licensing details.   