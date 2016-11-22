# Running Ladon

Once you have written an `Automation`, the logical next step is to execute that `Automation`. 

## The ladon-run executable

Ladon comes packaged with a simple automation runner, fittingly named `ladon-run`.

When you install the `ladon` gem, the gem installer will automatically add the `ladon-run` command to your `PATH`. The script that is executed is none other than the Ladon `Automation` you can find and review in this repository at `bin/ladon-run.rb`!

### Usage

If you've already installed `ladon`, go ahead and try it now: `ladon-run -h`. This should print out the usage details of the `ladon-run` utility:

```bash
ssnow-mbp15:ladon ssnow$ ladon-run -h
Usage: ladon-run [options]
    -a, --automation PATH            [REQUIRED] Path to the automation script to be executed
    -s, --automation_class NAME      Name of the Automation class to run.
    -b PHASE_LIST,                   Comma-separated list of phases to enter interactive mode BEFORE running
        --interactive_before
    -p PHASE_LIST,                   Comma-separated list of phases to enter interactive mode AFTER running.
        --interactive_post
    -f, --flags FLAGS                Comma-separated list of name:value pairs
    -r, --review                     Pause after automation completes
    -h, --help                       Prints this help message
```

#### Specifying Automations

The **only** required input is the `-a` option, which tells `ladon-run` where to locate the Ruby script containing the `Automation` you want to execute. 

This begs the question: what if the script contains multiple `Automation` implementations? If `ladon-run` detects multiple Automations as a result of loading the specified script, it will print out an enumeration of the detected class names and prompt you to pick one. However, if you pass in a value to the `-s` option, `ladon-run` will use the `Automation` whose class name matches the given option value. If no class exists by the given name, the utility will error out and terminate.

#### Configuring the Automation

As you know (since you read the documentation), `Automation`s can be designed to take in flags. Since they must be implemented with a reasonable default value, you're never required to pass in any flags. But what if you want to override the default values? That's what the `-f` flag is for! 

As the usage details above indicate, the `-f` option must be proceeded by a comma-separated list of `name:value` pairs. If you are only specifying a single flag, you do not need a comma.

#### Interactive Modes

The `-r`, `-b`, and `-p` options are probably