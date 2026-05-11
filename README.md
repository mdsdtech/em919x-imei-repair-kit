# Sierra Wireless EM919X Repair & Update Utility

⚠️ **NOTICE:** This is a "USE AT YOUR OWN RISK" tutorial and utility. The author and WirelessJoint.com are not responsible for any damage to your device or loss of data. Always ensure you have a backup of your data and understand the risks involved before proceeding.

## Overview
This repository provides a toolkit for repairing the IMEI and updating the modem generic firmware on the Sierra Wireless EM9190/EM9191 using a Windows PC. Note that anytime the IMEI is repaired, the firmware must also be updated in the order they are presented, or by selecting "ALL".

## Prerequisites
* The EM9191 must be installed in a USB to M.2 adapter that supports the EM919X 5G modems. 
* Ensure your M.2 adapter is compatible with the powering requirements of Sierra's 5G modems. 
* The kit assumes that the current firmware on the EM919X is `SWIX55C_01.07.13.00 2020/12/16` or newer. Old versions may require additional boot partition update files to operate correctly.

## Toolkit Contents

**1. TOOLS Folder** 
* `Sierra Wireless_SDX55_Drivers.exe`: Used for Windows to communicate with the modem. 
* `Huawei Modem Terminal`: Used to locate the COM Port number for the WWAN Modem. 
* `PuTTy Terminal`: Used to issue AT Commands to program the modem. 

**2. EM919X Folder**
* `EM919X_Repair_IMEI_and_Update_Firmware_v3.bat`: Used for information and automation. 
* Various `.cwe` and `.nvu` firmware files: Used for the updating process. 

## Credits
This tutorial and utility are provided with complements of **WirelessJoint.com**. 