# Configuring an Image Using the Image Configuration Tool

### Getting started

1) Unzip and open the Dark Blue folder downloaded from Github. 
	- Note: The configuration tool is currently only built for Windows.
1) Open the Dark Blue Configuration Tool. Portable is recommended over the 'Setup' version which will install Dark Blue like a standard program. The 'Portable' launcher is a shortcut to the executable in the 'portable' folder. The portable folder has to stay together. 
	- The configuration tool does not have to be run on a virtual machine, as it does not modify any settings of the system it is run on. It just produces a JSON file that is put on a virtual machine along with the generator. The configuration tool could be used on a virtual machine if desired, but isn't recommended as virtual machines might be slow depending on PC specs. 
2) The tool should launch and provide the option to load or create a new configuration. 

![Main](https://github.com/DarkBlueCTT/Dark-Blue/blob/main/.github/images/main.png?raw=true)

### Main Menu 
1) Choose to create a new configuration file or continue editing an existing one.
	- If creating a new file, choose an operating system by selecting either Linux or Windows.
2) A dialog will open asking you to select the path to the file to create or edit. 

<br>

### Home
- Write any desired text in the 'Readme' field. The 'GENERATE README' button will automatically populate allowed users and administrators and critical services/processes, which only works if those have been configured first, so this should be done last if desired.
- The points field sets the maximum number of points for the image that will be displayed on the scoring report. Nothing actually controls those points so the number of points that are actually possible could be over or under the specified amount. The rest of the image can be configured and then the estimated number of points can be taken from the automatically generated answer key if you don't want to keep track of the points to make sure they add up.

<br>

### Users
Users on both Linux and Windows can be scored in the following ways:
- The user should be deleted.
- The user needs to be added to the sudo/administrators group.
- The user needs to be removed from the sudo/administrators group.
- The user was falsely deleted.

The username specifies the name the user will be created with, and will be matched exactly. 

Allowed determines if the user is supposed to be on the system. If Allowed is checked, the user should be on the system and deleting them will result in a loss of points.

Administrator (Sudo on Linux) determines if the user should be in the administrator or sudo group. Starting sudo/administrator status is whether or not the user is in the sudo group when the scoring engine starts running. For example, if a user is created with Sudo/Admin set to true and Starting Sudo/Admin Status set to false,  they will be created as a standard user and should be added to the Sudo/Admin group to score points.

Example:

![Users](https://github.com/DarkBlueCTT/Dark-Blue/blob/main/.github/images/users.png?raw=true)

In this example image, the user cannot gain any points from modifying the user 'Tracer,' but can lose points if Tracer is removed from the system. The user ID is tracked, so a user cannot be created with the same name as a deleted user to regain lost points.

Similarly, Winston does not provide any opportunity for points, but points can be lost if he is deleted or removed from the Administrators group.

If Echo is added to the administrator group, points will be awarded. Points will also be awarded if Mercy is removed from administrators. 

Points will be gained when Widowmaker, Sombra, and Reaper are deleted from the system. In this example, Sombra is supposed to start as an administrator, but the Administrator box is not checked. Points will *not* be awarded if she is removed from the administrators group as she isn't supposed to be present on the system.

<br>

### Filepaths
Filepath scoring allows the scoring engine to check for the existence of arbitrary filepaths on the local filesystem. Arbitrary filepaths can be automatically created by the generator. In Windows, full paths starting at `C:\` work best, and on Linux the filepath will be joined with the HOME environment variable.

Files can be scored in the following ways: 
- The file at the path should be deleted.
- The file at the path should not be deleted. 
- It could likely also handle file creation, but would subtract points until the file is created. 

The filepath specifies the path on disk to the file that is being evaluated. 

Exist is whether or not the file *should* exist. If exist is unchecked, points will be gained when the file is deleted, if exist is checked points will be removed when the file is deleted. 

Create determines if the generator should create the filepath when it is run. It will attempt to create any directories in the path that might be missing. Currently, it can create any file with any extension, but the file will be empty. If Create is not checked, the file must be manually created before the scoring engine starts running.

Example:

![Filepaths](https://github.com/DarkBlueCTT/Dark-Blue/blob/main/.github/images/filepaths.png?raw=true)

Note: The textbox is static in size, but the entire path can be seen using a horizontal scroll, or holding shift while scrolling.

<br>

### Challenge Questions

Challenge Questions allow for testing of general computer security knowledge or questions specific to the image that is being played, they function similarly to the questions that appear on competition images.

Points will be awarded when the question is answered correctly. If the answer is modified after points are awarded, the points will be removed but won't trigger a negative message. If the question file is deleted, points will not be removed currently.

The Question Name specifies the name of the question file. All files will be created on the desktop of the user that is logged in when the generator  is run. All question files are automatically created. 

Question text is the content of the question that will be written to the file when the question is created. 

Answer specifies the answer to the question, which will be exactly matched, but case insensitively. The format of the answer is `answer: [ANSWER TEXT]`. For example, if the question asked is `What is the loopback address?` the answer would be scored correct if the file is saved with the user writing `answer: 127.0.0.1`. The answer keyword can appear as either `ANSWER:` or `answer:`, the whole answer string is converted to lowercase before it is evaluated. The colon after answer must be included. The answer can be a phrase of multiple words, but each word must be exactly matched including any punctuation that is included. 

Value determines how many points should be awarded when the answer is correct. 

Example:

![Questions](https://github.com/DarkBlueCTT/Dark-Blue/blob/main/.github/images/questions.png?raw=true)

<br>
<br>

## Windows Only Settings

### Services
Services can by found by opening the 'Services' utility. All services are scored according to their Service Name, *not* their Display Name. For example, Remote Desktop Services would be scored by its Service Name 'TermService'.

Services can be scored in the following ways:
- The service is running and should be stopped.
- The service is stopped and should be running.
- Note: While there are options present for startup states, these are not currently scored. In the future points will also be given for choosing the correct startup state.

Service name is the service name as it appears by right clicking on a service in the Windows Services utility and selecting 'Properties'. This is the name the service will be scored by. Common name is the display name that appears in the services list, and would likely be more recognizable and helpful to competitors. 

Default state and desired state have to deal with whether the service should be running or stopped. The generator currently does not automatically configure services to match their default state, so this must be done manually prior to the start of the scoring engine. 

Startup states allows the selection of the desired and default startup state for the service, however these are currently not scored.

Example:

![Services](https://github.com/DarkBlueCTT/Dark-Blue/blob/main/.github/images/services.png?raw=true)

<br>

### Firewall
The firewall allows for individual scoring of the three firewall states present on Windows machines: public, private, and domain. 

Firewalls can be scored by either turning them on or off, though generally in competition scenarios points are only awarded for enabling a firewall profile.

Starting state is the state the firewall should be in when the scoring engine starts. If starting state is checked, the firewall profile should be **on** when scoring starts. If it is unchecked, it should be off. The starting state is automatically configured by the generator.

Desired state determines whether the profile should be enabled. Desired state being checked means the profile should be enabled.

Example:

![Firewall](https://github.com/DarkBlueCTT/Dark-Blue/blob/main/.github/images/firewall.png?raw=true)

<br>

### Registry 
Registry scoring is the most complicated feature on Windows. It allows for the scoring of arbitrary entries in the Windows registry.

Note: Some Windows processes may continually alter their registry values, so a registry key used by Windows Defender, for example, that is set by the generator might be automatically changed to a different value after a few seconds, which might not match the expected behavior of the generator or scoring engine.

Registry keys can be scored against three states:
- Default: The default value is the value the scoring engine expects the key to be set to. No points are awarded when the default value is set.
- Positive: The value the scoring engine will award points for.
- Negative: The value the scoring engine will remove points for.

Currently, keys in HKEY_LOCAL_MACHINE and HKEY_CURRENT_USER can be scored. 

The keypath is the path to the registry key that should be scored, it does not include the HKEY root, or the name of the actual key to score. In the example, the key 'StringTest' at HKEY_LOCAL_MACHINE\\SOFTWARE\\Dark_Blue is going to be tested, so HKEY_LOCAL_MACHINE is selected, the Key path is set to SOFTWARE\\Dark_Blue, and the Entry name is set to StringTest.

The configuration tool does not expose different registry key types, but will try to automatically resolve them. Currently String, Hex, and Decimal key values work as expected and can be scored. 

If create is selected, the key will be created automatically, or if it already exists, be modified to match the default value. Registry paths must use backslashes, but forward slashes will be automatically converted when the path is saved to the file. Note this change will not be reflected in the text fields until the page is reloaded currently.

Positive and negative message are not required, if they are not provided the scoring engine will supply a generic message with the key path or entry name. Including these messages may be more helpful and better inform competitors why those points have been awarded. 

Example:

![Registry](https://github.com/DarkBlueCTT/Dark-Blue/blob/main/.github/images/registry.png?raw=true)

<br>

### Installed Programs
Installed programs allows for scoring of programs installed on the system.

NOTE: Only programs that create an entry in the registry at HKEY_LOCAL_MACHINE\\SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Uninstall can be scored. To verify whether a program can be scored, install the software on a virtual machine or physical machine and use the Installed Program Search utility to search for a specific program or generate a list of all installed programs on the system that can be scored. See the Wiki page for the Installed Program Search utility for more information on how to use that.

Programs can be scored by:
- Installing a given program.
- Uninstalling a given program.

Installed determines whether the program is installed when the scoring engine starts. The generator can NOT automatically install any programs, these must be configured manually on the virtual machine.

Desired determines whether the program should be installed. If installed is checked and desired is not, the program should be uninstalled to gain points. If installed is not checked and desired is, the program should be installed to gain points. If installed is checked and desired is checked, the program should not be uninstalled, but if it is points will be removed.

Example:

![Programs](https://github.com/DarkBlueCTT/Dark-Blue/blob/main/.github/images/programs.png?raw=true)

<br>
<br>

## Linux Only Settings

### Processes
Processes allows for scoring of processes that are currently running on the system. The list of running processes is generated using `ps -ef` and stripping out the name fields. The process name will be matched exactly against what appears in the output from `ps -ef`.

Processes can be scored by:
- Starting a process.
- Stopping a process. 

The default state is the expected state when the scoring engine starts. If default state is checked, the scoring engine expects that the process will be running when the scoring engine starts. 

Desired state is whether or not the process should be running. If desired state is unchecked and default state is checked, the process should be stopped. If default state is unchecked and desired state is checked, the process should be started. If both are checked, the process should already be running and should not be stopped, or points will be removed.

Create dummy determines whether a dummy process should be created. The dummy process will not do anything other than hold indefinitely in the background, but it will create an entry in `ps -ef` with the process name. This is performed automatically.

Example:

![Processes](https://github.com/DarkBlueCTT/Dark-Blue/blob/main/.github/images/processes.png?raw=true)

<br>

### Configuration Files
Configuration files are somewhat similar to the Windows Registry. Configuration files allows for scoring of arbitrary files in the proc filesystem. 

Configuration files can be scored against three values:
- Default value: The value the scoring engine expects the file to be set to when the scoring engine starts.
- Positive value: The value that will award points.
- Negative value: The value that will remove points. 

The file path field is the full path to the file. Files in `/proc` would simply begin with `/proc`. Technically this feature could be used to check contents of any file on the system, but because it is intended to score files in `/proc`, it might not be able to locate files outside of the working directory where generator and scoring engine are run. 

Default, positive, and negative values are verified with integers, strings may work but haven't been tested.

Create will not create files in `/proc`, but if the create field is checked the generator will attempt to modify the contents of the file to make match it to the default value.

Positive and negative messages do not have to be included, if they are not the scoring engine will use a default message. 

Example:

![Configuration files](https://github.com/DarkBlueCTT/Dark-Blue/blob/main/.github/images/config.png?raw=true)

<br>

### Installed Packages
Installed Package scoring scores the list of packages installed listed by `dpkg -l`. The package name must be matched exactly as it appears in the list.

Packages can be scored by:
- Installing a package.
- Uninstalling a package.

Installed determines whether the package should be installed when the scoring engine starts. The generator currently does not automatically install packages, so these must be configured manually.

Desired determines whether the package should be installed. If installed is checked and desired is not checked, the package should be uninstalled. If installed is unchecked and desired is checked, the package should be installed. If both are checked, the package should already be installed and should not be uninstalled.

Example:

![Installed packages](https://github.com/DarkBlueCTT/Dark-Blue/blob/main/.github/images/packages.png?raw=true)