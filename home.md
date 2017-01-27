# Ladon - A Software Modeling and Automation Framework

[![build status](https://gitlab.athenahealth.com/ladon/ladon/badges/master/build.svg)](https://gitlab.athenahealth.com/ladon/ladon/commits/master) [![coverage report](https://gitlab.athenahealth.com/ladon/ladon/badges/master/coverage.svg)](https://gitlab.athenahealth.com/ladon/ladon/commits/master)

Ladon provides tools for **modeling** how to use software systems. When you build a Ladon **model** for a piece of software, you are creating a knowledge base documenting what the software is designed to do, as well as when and how it can do those things. As a result, each Ladon model can facilitate interaction the software it models. 

This is a powerful feature, so Ladon also exposes tools for **automating** software through these models. Automations written using the Ladon framework automatically get a bunch of useful tools built into them, and they also should be more sustainable due to their use of the models you write.

## Getting Started

New to Ladon? Simply [install the Ladon framework](installing-ladon). Once you've done this, you can [write some Ladon code](writing-ladon). When you have an **automation** written, [running it is easy](running-ladon)!

The Ladon framework was created to solve make end-to-end automation feasible; we encourage you to [read up on the philosophy](understanding-ladon) behind the project.

####  Repository Structure
  
   - `bin/`: Contains useful executables that are installed onto your path when installing the Ladon framework gem.
   - `lib/`: Contains the Ladon framework source code.
   - `spec/`: RSpec BDD-style test implementations for the Ladon framework `lib/` code.
   - `README.md`: The project's README, you rascal. You knew that.
   - `LICENSE.txt`: Authoritative licensing details. 
   - `CHANGELOG`: Per-version framework revision log.
   - `CONTRIBUTING.md`: Specifies the requirements for contributing to the Ladon framework. See the "Contributing to Ladon" section above for complete details.

#### Contributing

Want to work on Ladon? Contributions are welcome! Just remember to [follow the guidelines!](contributing-to-ladon)

## Credits

Ladon was architected and implemented at **athenahealth** by [Snow](https://github.com/imjonsnooow).

## License

See [LICENSE.txt](LICENSE.txt) for authoritative licensing details.   