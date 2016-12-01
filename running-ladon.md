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

#### Interactive Mode

The `ladon-run` executable is not merely a tool for running a script and waiting for it to complete -- after all, there's more to working with and reasoning about software than that! This utility sports an **interactive mode**, meaning that it is capable of dropping you into an interactive debugging session at various points during the execution of the `Automation`.  

During interactive mode, you have access to the Automation that `ladon-run` is harnessing, as well as *any component of that Automation*, including its configuration, current result data, underlying model (in the case of `ModelAutomation`s), etc. This is pretty nifty.

This is what the `-r`, `-b`, and `-p` options are designed to facilitate! 

The `-r` option will drop you into **interactive mode** after all phases of the `Automation` have completed. This is primarily useful for interrogating Ladon's intermediate representation of the `Automation` result.

The `-b` and `-p` options are similar; if specified, they each require a comma-separated list of `Automation` phase names. These options are for dropping you into **interactive mode** before and after specific phases are processed, respectively. For example, if you want to pause execution after a phase called `config` and before a phase called `cleanup`, you would use `-b cleanup -p config`. **Note:** if you specify an invalid phase name, it will be ignored.

##### Interactive Mode Notes

* When you are inserted into an interactive session, you will remain in that session until you enter the `exit` command. 
  * Upon doing so, `ladon-run` will automatically resume automatic execution. Nifty.
* Enter the `target_automation` command to access the `Automation` that `ladon-run` is harnessing.
  * You can call methods on the `target_automation` as you would normally (for example, try `target_automation.result`!)
* The **interactive mode** is facilitated via `pry`, which is the reason for `ladon` requiring it as a dependency
  * Want to go interactive directly in your automation or model? Use a `binding.pry` statement and `ladon-run` will automatically enter interactive mode
  * Install the [pry-byebug gem](https://github.com/deivid-rodriguez/pry-byebug) to get `byebug`-style debugging features automatically in your interactive sessions!
  * Install the [pry-stack_explorer gem](https://github.com/pry/pry-stack_explorer) to get nifty call stack exploration tools automatically in your interactive sessions!

---------------------------------------

**Next:** [Contributing to Ladon](contributing-to-ladon) 