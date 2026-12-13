<h1 align="center">Eventide H9 - Preset and Firmware Editor for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ffa500?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Eventide H9 - preset editor, H9 Control, Harmonizer pedal, firmware updater</i></p>

<p align="center"><img src="./assets/cover.png" alt="Eventide H9 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Install in One Click</h2>

<p align="center">
  <a href="https://gibson6.github.io/eventide-h9/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Eventide H9

Eventide H9 is the official Windows control application for the H9 Harmonizer pedal line. Built by Eventide Audio, it manages presets, algorithm parameters, and firmware over USB or Bluetooth, and works with the H9, H9 Core, and H9 Max stompboxes.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB |
| Connectivity | USB 2.0 port | USB 2.0 port plus Bluetooth 4.0 adapter |
| Storage | 200 MB free | 500 MB free |
| Pedal firmware | H9 firmware 5.0 | Current H9 firmware release |

## Recipes
​
### Recipe 1: Connect the H9 pedal to H9 Control

Establish a USB or Bluetooth link so the editor detects your pedal.

1. Power the H9 with a 9V center-negative supply and connect a USB cable to the PC.
2. Launch H9 Control and wait for the device list to populate.
3. Select your H9 from the device dropdown in the upper left.
4. Confirm the pedal name and firmware version appear in the status bar.

**Gotcha:** Bluetooth pairing requires the H9 to be set to Bluetooth mode in its system menu, otherwise the device stays hidden.

### Recipe 2: Save the current pedal preset to a PC preset list

Archive a sound you dialed in on the hardware before overwriting it.

1. Select the active preset slot in the H9 Control preset list.
2. Click the Save As button in the preset toolbar.
3. Name the preset and choose a target preset list, such as My Presets.
4. Click Save to write the entry to the local database.

**Gotcha:** Saving to a PC list does not push the preset back to the pedal until you explicitly send it to a slot.

### Recipe 3: Load a preset onto the pedal

Send a stored PC preset to a specific H9 preset slot.

1. Open the preset list containing the sound you want.
2. Drag the preset onto the target slot number in the pedal view.
3. Confirm the overwrite prompt if the slot is occupied.
4. Wait for the transfer indicator to finish before unplugging USB.

**Gotcha:** Preset slots marked as factory content can be overwritten but not restored without a factory reset.

### Recipe 4: Adjust algorithm parameters and store the result
​
Tweak a loaded algorithm and keep the edit on the pedal.

1. Click the algorithm name in the pedal view to open its parameter page.
2. Move the on-screen knobs or type values into the parameter fields.
3. Press the Store button and pick a destination slot.
4. Confirm to commit the parameter set to the pedal.

**Gotcha:** Parameter edits live in a temporary buffer and are lost if you switch presets before storing.

### Recipe 5: Update H9 firmware through H9 Control

Install the latest firmware release on the connected pedal.

1. Open the pedal menu and choose Update Firmware.
2. Let H9 Control query the current release and download it.
3. Keep the USB cable connected and click Start Update.
4. Wait for the pedal to reboot and the version number to refresh.

**Gotcha:** Interrupting a firmware write can leave the pedal in bootloader mode, so avoid closing the app mid-update.

### Recipe 6: Back up and restore all presets

Export your preset library before a major change and reload it later.
​
1. Open the File menu and choose Backup Presets.
2. Pick a destination folder and save the backup file.
3. To restore, choose Restore Presets and select the saved file.
4. Confirm the merge or overwrite option and let the import finish.

**Gotcha:** Restoring a backup overwrites matching slot numbers, so export the current state first if you want to keep it.

## FAQ

### Can H9 Control manage more than one H9 pedal at a time?

Yes, multiple pedals can appear in the device list, but only one is active in the editor at a time. Switch devices from the dropdown before sending presets.

### Does H9 Control transfer presets over Bluetooth?

Preset transfer and parameter editing work over Bluetooth on supported adapters. Firmware updates are more reliable over a wired USB connection.

### Where does H9 Control store presets on the PC?

Presets live in a local database managed by the application. Use the Backup Presets command to export them to a portable file.

### Can I edit presets while the pedal is in a live set?

Edits are sent to the pedal as you make them, so changes are audible immediately. Store the preset or the edit is discarded on the next preset change.

## Notes
​
Eventide, H9, and Harmonizer are trademarks of Eventide Audio. H9 Control is the official Eventide application for Windows. This page is an informational guide and is not affiliated with or endorsed by Eventide Audio.

<!-- m:cd7543643a -->
