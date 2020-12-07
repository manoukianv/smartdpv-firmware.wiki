# Troubleshooting

## During my dive the DPV stop after 5min and restart only 20min later
This is a correct functionality : you are in demo mode.
[[Check the serial management wiki page|HowTo Manage Serial Keys]]

## I change setup in SmartDpv tabs but nothing appends
You have to reboot the controller with the "reboot" button to take into a count changes.

## I setup my speed but motor spin at full speed when i want to check them
This is the "Dive mode" in the SmartDPV tabs, uncheck it and reboot to test setup on the ground.
**Don't dive with this option disable !** 
Go to dive = Check the Dive Mode, else speed are wrong underwater.

## The motor doesn't spin clearly
This is an issue with the position sensor calibration. [Process a new calibration](https://youtu.be/kgkOI_NvDJc?t=107)

## I plug the USB cable, but can't connect
You need to plug the main battery to power on the controller and wait few seconds to initialise the USB serial port.
The usb cable didn't power the controller to protect your computer

## How do I know which serial port to use?
In Windows open a Powershell and type in this command :  `wmic path Win32_SerialPort Where "PNPDeviceID LIKE '%VID_0483%'" Get DeviceID`

This will give you something like this : `DeviceID COM3` if you have a connected controller

# How To
[[How to save/restore my serial number|HowTo Manage Serial Keys]]

[[How to upgrade firmware|HowTo-Upgrade Firmware]]

[[How to restore default setting|HowTo-Restore Default]]

[[How to calibrate sensor|HowTo-Calibrate Sensor]]