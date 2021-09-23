# Creating a Virtual Machine

The Dark Generator and scoring engine should only ever be run in a virtual machine image. While no such effects have been observed, a failure of the program could result in an insecure operating system environment, loss of system functionality, or loss of data. 

The following briefly describes how to create a virtual machine image. For more information, refer to a video or written guide that explains in depth how to create a virtual machine for the desired operating system.

## Windows
1) Download and install Oracle VirtualBox.
2) Download the Windows Media Creation Tool from Microsoft to create a Windows 10 ISO.
3) Open VirtualBox and select new machine.
4) Select Version Windows 10 (64-bit).
5) Name the VM, allocate memory to the virtual machine based on available system memory, and click create.
6) Allocate additional system resources like CPU cores and video memory in the VM settings if desired. 
7) Start the virtual machine and add the Windows 10 ISO using the pop up that appears.
8) Follow the Windows set up process. Note: In order to bypass entering or creating a Microsoft account and use a local account (highly recommended) you will have to remove the network device by selecting 'Devices' from the VM window, selecting 'Network' and unchecking 'Connect Network Adapter,' which will then allow you to create a local account. For old Windows 10 ISOs, this may not be the case, but will likely be a problem with any ISOs created after May 2020. Remember to re-enable the network device after user account creation is completed.

## Linux (Ubuntu)
1) Download and install Oracle VirtualBox.
2) Download an Ubuntu ISO from the Canonical website.
3) Open VirtualBox and select new machine.
4) Select Type Linux and Version Ubuntu (64-bit).
5) Name the VM, allocate memory to the virtual machine based on available system memory, and click create.
6) Allocate additional system resources like CPU cores and video memory in the VM settings if desired. 
7) Start the virtual machine and add the Ubuntu ISO using the pop up that appears.
8) Follow the Ubuntu set up process.