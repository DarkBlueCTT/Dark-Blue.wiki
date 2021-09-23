# Running the Generator
It would be easiest to download the generator and scoring engine on the virtual machine from the Github release. If desired, they can be loaded from the host computer using drag and drop or shared files, which requires installing VirtualBox Guest Additions on the virtual machine. One of these methods could also be used to load the .JSON file produced by the image configuration tool.

## [Check the output of the back end help flag here.](https://github.com/DarkBlueCTT/Dark-Blue/wiki/Back-End-Flags)

## Loading the Generator and Configuration File

The generator and scoring engine are packaged together and compiled to binary executables for Linux or Windows, called `Dark_Blue_Linux` or `Dark_Blue_Windows`, respectively. Each will only work with the designated operating system. 

After creating a virtual machine image, the generator and scoring engine executables must be moved onto the VM in some way. This can be done by:
- Downloading the ZIP file from the releases in the Github repository, unzipping it, and grabbing the exectuable. 
- Enabling shared folders or drag and drop between the host machine and the virtual machine.

The JSON file created by the image configuration tool or downloaded from another team on the internet can be moved onto the virtual machine by:
- Downloading the file from the internet source.
- Uploading the file to an internet storage service, like Google Drive, Dropbox,or OneDrive.
- Enabling shared folders or drag and drop between the host machine and virtual machine.
- Uploading the file to a personal Github repository and downloading it on the virtual machine, or copying the contents of the file from the Github website and pasting them into a file created on the virtual machine. 

<br>

## Running the Generator
See the wiki page for the generator to see all of the flags for the generator and what they mean. The `-c` flag is currently inoperative as there is not a GUI version of the generator or scoring engine available, so the flag is currently ignored.

After unzipping the generator, move the executable to the desktop of the current user. This is not technically required, but makes it easier. 

Any items listed as requiring manual configuration should be completed prior to running the generator, as the scoring engine will start running immediately afterward.

**It is strongly recommended that the virtual machine be shutdown and cloned after manual configuration and before running the generator. It is also recommended to take a screenshot of the original image before running the generator to avoid wasting time reconfiguring images.**

See [Making Snapshots and Clones](https://github.com/DarkBlueCTT/Dark-Blue/wiki/Making-Snapshots-and-Clones)

<br>

#### Windows
1) Open a command prompt or PowerShell window as an Administrator. This can be done by using the search bar to search for either 'command prompt' or 'PowerShell,' right clicking on the result, and selecting 'Run as administrator'.
2) Navigate to the directory where the executable Dark Blue back end program is, the desktop of the user is recommended. This can be done with the `cd` command followed by the file path to the user's desktop starting at `C:\`. 
3) Type `.\Dark_Blue_Windows.exe`, followed by any desired command line arguments. 
4) The only required flag is the `-f` flag, followed by the name of a file. The file should be a `.json` format and include the configuration for a Dark Blue virtual machine image. It is recommended to place both the executable Dark Blue file as well as the JSON file on the desktop, or at least in the same directory. Example: `.\Dark_Blue_Windows.exe -f training_round_one.json` would load the file `training_round_one.json` which is in the same directory as `Dark_Blue_Windows.exe`.
5) The generator will run and automatically configure any items that are able to be automatically configured by the generator, while also setting up the scoring engine. The scoring engine will start running immediately after the generator is complete.

#### Linux
1) Open a terminal. This can be done easily by right clicking on the desktop and selecting 'Open terminal here'.
2) Navigate to the directory where the Dark Blue back end program is, the desktop of the user is recommended.
3) Type `./Dark_Blue_Linux`, followed by any desired command line arguments. Note: You may have to make the file executable using the command `chmod u+x Dark_Blue_Linux` before running.
4) The only required flag is the `-f` flag, followed by the name of a file. The file should be a `.json` format and include the configuration for a Dark Blue virtual machine image. It is recommended to place both the executable Dark Blue file as well as the JSON file on the desktop, or at least in the same directory. Example: `./Dark_Blue_Linux -f training_round_one.json` would load the file `training_round_one.json` which is in the same directory as `Dark_Blue_Linux`.
5) The generator will run and automatically configure any items that are able to be automatically configured by the generator, while also setting up the scoring engine. The scoring engine will start running immediately after the generator is complete.