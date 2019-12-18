Please ensure that you follow all of the steps.

## 1. Unmount the Guest Additions ISO in both the VM and Virtual Box

Unmount the Guest Additions ISO from the VM as well as Virtual Box.

### 1.1 Unmounting Guest Additions in the VM (Virtual Machine):

Open the File Manager in your Xubuntu installation by clicking the Menu button ![Xubuntu Menu Button](./images/xubuntu-home-small.png) in the top-left corner of the Xubuntu VM, then selecting File Manager.

[[guest-additions-menu-and-fm.png|alt="Menu and File Manager"]]

Look at `Devices` on the left-hand side of the File Manager, look for a name similar to `VBox_GAs_6.0.14` and click the Eject button.

[[guest-additions-iso-fm-eject.png|alt="Eject ISO in File Manager"]]

Note: Do not be concerned if you do see the Guest Additions ISO mounted in the File Manager. Please continue with the steps.

### 1.2 Unmounting Guest Additions in the VM (Virtual Machine):

Shutdown the VM then open Virtual Box.

Look under Storage and click the filename that appears next to `IDE Secondary Master`. A pop-up window will appear where you should then select `"Remove disk from Virtual Drive"`.

[[guest-additions-vb-unmount.png|alt="Eject ISO in Virtual Box"]]

Once you have unmounted the ISO, it should state `[Optical Drive]: Empty` instead of showing a file name as seen below.

[[guest-additions-vb-unmounted.png|alt="Eject ISO in Virtual Box"]]

Note: Do not be concerned if you do see the Guest Additions ISO mounted in Virtual Box. Please continue with the steps.

## 2. Mount Guest Additions from the Virtual Box VM Title Bar:

Start your VM and wait for the Operating System to load.

Once the Operating System has loaded, click `Devices` at the top of the screen and then select `Insert Guest Additions CD Image...` at the bottom of the dropdown menu.

[[guest-additions-vm-devices-insert-iso.png|alt="Insert Guest Additions ISO"]]

## 3. Open Terminal in the Mounted Guest Additions ISO:

A folder should open automatically showing the files of the Guest Additions ISO.

[[guest-additions-vm-gas-folder.png|alt="Guest Additions ISO Folder"]]

Right-click on an empty space in this folder to bring up a context menu, and then select `"Open Terminal Here"`.

[[guest-additions-vm-open-terminal.png|alt="Guest Additions Context menu"]]

The Terminal will then look as follows when opened:

[[guest-additions-vm-terminal-opened.png|alt="Terminal opened in ISO folder"]]

## 4. Run the following commands before installing Guest Additions:

In the Terminal that has opened, run these commands one at a time:

**CAUTION!** IT MAY APPEAR THAT YOUR TERMINAL HAS BECOME FROZEN WHEN RUNNING ONE OR SOME OF THE FOLLOWING COMMANDS. DO **NOT** REBOOT YOUR COMPUTER OR VM, PLEASE ALLOW IT TO FINISH. REBOOTING YOUR COMPUTER/VM DURING THESE PROCESSES CAN CORRUPT THE VIRTUAL DISK OF YOUR VM AND THE VM WILL NO LONGER WORK.

**NOTE:** You will most likely be prompted for your password when running these commands. It may not appear that the Terminal is accepting any input when typing in your password. This is a security precaution of linux. Please continue to type in your password and press `Enter` when done.

`sudo apt update`

`sudo apt upgrade`

`sudo apt install gcc make perl`

## 5. Run the Guest Additions installation command:

Once the commands above have finished, please run the following command in the Terminal that you previously opened. This will install Guest Additions to your Xubuntu OS (Operating System):

**CAUTION!** IT MAY APPEAR THAT YOUR TERMINAL HAS BECOME FROZEN WHEN RUNNING THE FOLLOWING COMMAND. DO **NOT** REBOOT YOUR COMPUTER OR VM, PLEASE ALLOW IT TO FINISH. REBOOTING YOUR COMPUTER/VM DURING THIS PROCESS CAN CORRUPT THE VIRTUAL DISK OF YOUR VM AND THE VM WILL NO LONGER WORK.

`sudo sh VBoxLinuxAdditions.run`

Your Terminal will similar to below once it begins installing.

[[guest-additions-vm-gas-installing.png|alt="Guest Additions installing"]]

## 5. Turn on Shared Clipboard between the Host and your VM:

Once Guest Additions has finished installing, you can turn on Copy Pasting between your Host and the VM.

Select `Devices` from the Virtual Box title bar of your VM, navigate into `Shared Clipboard` and select `Bidirectional`.

[[guest-additions-vm-shared-clipboard.png|alt="Enabling Shared Clipboard"]]

## 6. Reboot your VM:

You are now free to reboot your VM. Once it has rebooted you are done with the Guest Additions installation procedure.
