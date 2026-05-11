# Sierra Wireless EM919X Repair & Update Utility

[cite_start]⚠️ **NOTICE:** This is a "USE AT YOUR OWN RISK" tutorial and utility[cite: 2].

## Overview
[cite_start]This repository provides a toolkit for repairing the IMEI and updating the modem generic firmware on the Sierra Wireless EM9190/EM9191 using a Windows PC[cite: 3]. [cite_start]Note that anytime the IMEI is repaired, the firmware must also be updated in the order they are presented, or by selecting "ALL"[cite: 17]. 

## Prerequisites
* [cite_start]The EM9191 must be installed in a USB to M.2 adapter that supports the EM919X 5G modems[cite: 4].
* [cite_start]Ensure your M.2 adapter is compatible with the powering requirements of Sierra's 5G modems[cite: 5].
* [cite_start]The kit assumes that the current firmware on the EM919X is `SWIX55C_01.07.13.00 2020/12/16` or newer[cite: 18]. [cite_start]Old versions may require additional boot partition update files to operate correctly[cite: 20].

## Toolkit Contents

**1. [cite_start]TOOLS Folder** [cite: 9]
* `Sierra Wireless_SDX55_Drivers.exe`: Used for Windows to communicate with the modem[cite: 10].
* [cite_start]`Huawei Modem Terminal`: Used to locate the COM Port number for the WWAN Modem[cite: 11].
* [cite_start]`PuTTy Terminal`: Used to issue AT Commands to program the modem[cite: 12].

**2. [cite_start]EM919X Folder** [cite: 13]
* [cite_start]`EM919X_Repair_IMEI_and_Update_Firmware_v3.bat`: Used for information and automation[cite: 14].
* [cite_start]Various `.cwe` and `.nvu` firmware files: Used for the updating process[cite: 15].

## Credits
[cite_start]This tutorial and utility are provided with complements of **WirelessJoint.com**[cite: 29, 90, 155, 163].