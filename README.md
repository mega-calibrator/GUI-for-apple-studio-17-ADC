# GUI-for-apple-studio-17-ADC
This program allows for full utilization of a clear Apple Studio Display on modern Windows.

<div align="center">
  
![Screenshot of DDC GUI](assets/screenshot.png)

</div>

## Credits
rdbende's [Sun-Valley](https://github.com/rdbende/Sun-Valley-ttk-theme) tkinter theme

newAM's [monitorcontrol](https://github.com/newAM/monitorcontrol) API

beta testers

## Hardware requirements

Intended for Apple M7768, commonly known as the Studio Display ADC or Studio Display 17" ADC 

You must use the USB connection to the monitor

You must use a native VGA connection (RAMDAC) or a VGA connection bridged by a DisplayPort DAC
  - Tested on StarTech adapter (UPC: 065030836883)

HDMI DACs are not supported

## Building from source
Install [Python](https://www.python.org/downloads/windows/) with `pip` for windows 

Clone the repository, change to the GUI-for-apple-studio-17-ADC directory, and run

```
pip install --upgrade
```

## Running
Open the executable 

If installed from source:

Run `adccrtgui`

## Usage
Power the monitor on and off, run a degauss cycle, and adjust the geometry, all with your mouse and keyboard!

## Notes
Due to how the monitor is controlled, if you have multiple units connected, then the power toggles will be labeled separately from the main adjustment options

The read button should be used after changing the resolution

The monitor will forget the changes made through software if you change resolution or power cycle
<br/>
Please use the write button to confirm your changes and save to the monitor NVRAM
