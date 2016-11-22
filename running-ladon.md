# Running Ladon

Once you have written an `Automation`, the logical next step is to execute that `Automation`. Ladon comes packaged with a simple automation runner, fittingly named `ladon-run`.

## The ladon-run executable

When you install the `ladon` gem, the gem installer will automatically add the `ladon-run` command to your `PATH`. The script that is executed is none other than the Ladon `Automation` you can find in this repository at `bin/ladon-run.rb`!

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