```
usage: Dark_Blue_Windows [-h] [-f FILEPATH] [-c] [-s] [-g] [-d] [-v] [-l LOG] [-i INTERVAL] [-n] [-r]

Allows for command line configuration of the Dark Blue generator and scoring engine.

optional arguments:
  -h, --help            show this help message and exit
  -f FILEPATH, --filepath FILEPATH
                        Path to Dark Blue JSON file.
  -c, --command-line    (Not implemented, GUI in progress) Set generator and scoring engine to run in command-line only mode instead of GUI mode.
  -s, --scoring-only    Do not run the generator, instead only configure and run the scoring engine.
  -g, --generator-only  The generator will run without configuring or running the scoring engine.
  -d, --debug           Enables debug logging output for generator and scoring engine.
  -v, --full-debug      (Not implemented) Scoring engine will write the configuration of each object to the HTML scoring report
  -l LOG, --log LOG     Path to where the log file will be written.
  -i INTERVAL, --interval INTERVAL
                        Length of scoring engine interval.
  -n, --notifications   Disables notifications. Notifications are enabled by default.
  -r, --resume          Resumes scoring a saved scoring engine image.
```