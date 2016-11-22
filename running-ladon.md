# Running Ladon

Once you have written an `Automation`, the logical next step is to execute that `Automation`. Ladon comes packaged with a simple automation runner, fittingly named `ladon-run`.

## The ladon-run executable

When you install the `ladon` gem, the gem installer will automatically add the `ladon-run` command to your `PATH`. The script that is executed is none other than the Ladon `Automation` you can find in this repository at `bin/ladon-run.rb`!

### Usage

If you've already installed `ladon`, go ahead and try it now: `ladon-run -h`. This should print out the usage details of the `ladon-run` utility:

```bash
echo $PATH
wat
ls
```