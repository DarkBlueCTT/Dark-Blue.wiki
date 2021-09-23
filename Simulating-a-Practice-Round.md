# Simulating a Practice Round

## Starting the Scoring Engine

The scoring engine should automatically run after the generator is run. If the generator only flag is set, Dark Blue can be re-run with the scoring only flag to start the scoring engine.

<br>

## Resuming the Scoring Engine

If the virtual machine image is restarted or crashes, the scoring engine can be resumed using the `-r` flag. If an error occurs, the crash might have affected the image of the scoring engine saved on the virtual machine. In this case, scoring could be resumed by running Dark Blue with the scoring only flag.