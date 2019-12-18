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

[[guest-additions-vb-unmount.png|alt="Eject ISO in Virtual Box"]]
