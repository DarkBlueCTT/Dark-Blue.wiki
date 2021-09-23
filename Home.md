# The Dark Blue CyberPatriot Training Tool

<br>

# Features

## Image Configuration Tool
- Configure a practice image for either Linux or Windows using a simple user interface. 
- Saves configuration as a human-readable .JSON file which can be easily shared.
- Automatic answer key and readme file generation.

## Generator 
- Automatic user, file, and challenge question configuration.
- Configures the scoring engine to simulate a practice round according the specification in the .JSON file.

### Windows
- Automatic registry entry configuration and firewall state configuration. 

### Linux
- Automatic process creation, configuration file (/proc interface) configuration.

## Scoring Engine
- Configurable scoring interval.
- Scoring report generation after every score.

<br>
<br>
<br>

# Getting Started

### [How it Works](https://github.com/DarkBlueCTT/Dark-Blue/wiki/How-it-Works)
### [Configuring an Image Using the Image Configuration Tool](https://github.com/DarkBlueCTT/Dark-Blue/wiki/Configuring-an-Image-Using-the-Image-Configuration-Tool)
### [Creating a Virtual Machine](https://github.com/DarkBlueCTT/Dark-Blue/wiki/Creating-a-Virtual-Machine)
### [Running the Generator](https://github.com/DarkBlueCTT/Dark-Blue/wiki/Running-the-Generator)
### [Simulating a Practice Round](https://github.com/DarkBlueCTT/Dark-Blue/wiki/Simulating-a-Practice-Round)

<br>

# Known Issues in Alpha 1.0.0

Please check the [GitHub repository](https://github.com/DarkBlueCTT/Dark-Blue/issues) for more up-to-date information as well as to submit bug reports.

- The back end generator does not check each object in the JSON file to make sure it has the correct fields to create the object for the scoring engine. If an item in the JSON file is missing a field, the generator will likely terminate with a KeyError. Checking of JSON objects is being reimplemented and will stop the generator from terminating when this issue occurs. 
- Reloading when using the image configuration tool either by using Control+R, F5, or the Refresh button in the settings panel kind of breaks everything and will force you to re-open the tool and reload your configuration file. No data should be lost, but it's still kind of annoying. Please don't reload.
- Scoring of Windows service startup states is currently not implemented.
- There's currently no GUI for the generator/scoring engine.
- There are some instances of question files being scored twice on Windows. Only happens sometimes.

<br>

# Contributing 

Check back soon for contributing guidelines.

<br>