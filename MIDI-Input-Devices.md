Instruments in MIMI can also be played using a MIDI Input Device (such as a digital piano or synthesizer) connected to your PC.

## 1. The Device Config Screen

To configure which MIDI Input Device MIMI Instruments should receive notes you can use the Device Config Screen which can be opened at any time with a key bind (default **Home**) or by running the `/mimi config` command.

![image](https://github.com/user-attachments/assets/bac42d47-bf64-446c-a96f-6bf7646c3178)

### Configuring a Device

The Device Config Screen shows a list of MIDI Input Devices detected by your system at the bottom. Use the arrows to step through the devices and the save button to select one which will be saved and used by default if you restart the game.

The device that you have selected will appear at the top of the Device Config Screen. The light next to the device name will change colors based on the device's status.

- **Green**: The device is ready to use.
- **Yellow**: The game must be restarted to configure this device.
- **Red**: The device is no longer available or is incompatible.

## 2. Connecting MIMI Instruments

Once you have a MIDI Input Device selected and ready to use you can send notes from the device to MIMI by enabling the _"Sys MIDI Device"_ toggle in the instrument's MIDI Settings. You will also need to enable the MIDI Channels on the instrument that your MIDI Input Device sends its notes to (usually channel 1 or 2), or just enable all of them to be safe. 😄

You should now be able to play notes on your MIDI Input Device and hear them played by your instrument. In the same way as with Transmitters, your MIMI instrument will continue to play any MIDI Input Device notes once you close the Instrument Screen as long as you continue to hold or remain seated at the instrument.

## 3. Troubleshooting

Sometimes MIDI Devices and Minecraft don't get along very well so here are some things to try if it just won't work.

### Device Doesn't Show
 1. Plug it in and ensure it's detected by your PC before starting Minecraft.
 2. Restart it and/or unplug it and plug it back in. Seriously, this fixes most problems for me like 70% of the time!

### Device Is Red
 1. The same things from _"Device Doesn't Show"_.
 2. Ensure the device is not already being used by another program on your PC. Most MIDI Input Devices can only be used by one program at a time.
