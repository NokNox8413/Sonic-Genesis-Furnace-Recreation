# Sonic Genesis Furnace Recreation by NokNox8413

## Current Status:
Available in This Repository
- Sonic the Hedgehog
- Sonic the Hedgehog 3
- Sonic & Knuckles

In Development
- Sonic 3 Prototype
- Sonic 3D Blast (Genesis)
- Sonic the Hedgehog 2

Progress Update
The primary focus of the project is currently the completion of the Sonic 3 & Knuckles Furnace recreations. Most files have already been recreated, with only a small amount of verification, cleanup, and refinement remaining before the set is considered complete.
Additional projects for Sonic 2, Sonic 3 Prototype, and Sonic 3D Blast will continue to be added as development progresses.

## A collection of Furnace Tracker recreations of music includes:
Sonic 1,
Sonic 2,
Sonic 3,
Sonic & Knuckles,
Sonic 3 Prototype,
Sonic 3D Blast (Genesis)

All recreations are designed to be as accurate as possible to the original Sega Genesis / Mega Drive music, with note data, instruments, samples, timing, and playback behavior referenced directly from SMPS source material where available.

## Requirements
Warning: These recreations are intended for the **latest Furnace Tracker nightly build**. They may not open correctly in stable releases due to the use of newer features and format changes.
Nightly builds can be downloaded from the official Furnace repository:
https://nightly.link/tildearrow/furnace/workflows/build/master

## Accuracy
Music data was reconstructed and verified using original SMPS data, disassemblies, VGM logging, and Genesis hardware-accurate emulation.

## Special attention was given to
FM instrument accuracy,
PSG note mapping,
PSG noise channel behavior,
DAC sample rates,
Tempo matching,
Loop accuracy,
Channel allocation,
Driver-specific playback behavior,
Tools Used,
Conversion Utilities,
VGM Tools,
Used for extracting and converting VGM music data.
https://vgmrips.net/wiki/VGM_Tools

## SMPS Optimizer
Used for optimizing SMPS music data prior to analysis.
https://sonicresearch.org/community/index.php?threads/smps-optimizer.3001/

## SMPS2ASM
Used for converting SMPS binaries into readable assembly source code.
https://forums.sonicretro.org/threads/smps2asm-and-improved-s-k-driver.26876/

## VGM2FUR
Used as a reference and conversion aid for Furnace projects.
https://github.com/std282/vgm2fur

## Testing
Kega Fusion 3.64
Genesis/Mega Drive emulator used for playback comparisons.
https://segaretro.org/Kega_Fusion

BlastEm (Nightly Build for viewing oscilloscope)
Used for hardware-accurate playback verification.
https://www.retrodev.com/blastem/

## AMPS Documentation
Used for identifying and matching SMPS tempo values and playback behavior.
https://github.com/Awuwunya/AMPS

## Source References
Sonic 1 Disassembly
https://github.com/sonicretro/s1disasm/tree/AS

Sonic 2 Disassembly
https://github.com/sonicretro/s2disasm

Sonic 3/Sonic & Knuckles Disassembly
https://github.com/sonicretro/skdisasm/tree/master

FlameDriver
Provides source SMPS music data and driver information for Sonic 3D Blast.
https://github.com/flamewing/flamedriver/tree/master

## Acknowledgments
A special thank you to DGC Pictures Entertainment for providing information regarding instrument accuracy, composers, arrangers, and song metadata used throughout this project.
A huge thank you to STD282 for sharing knowledge about SMPS music structure, explaining how SMPS commands map to Furnace Tracker, and for creating vgm2fur, which served as a valuable reference during the recreation process.
Thank you as well to everyone else who shared information, answered questions, and offered guidance throughout the development of these recreations. Your knowledge and assistance were greatly appreciated.

## Notes
This repository is a fan project intended for preservation, research, and educational purposes.
All music, characters, and game assets belong to SEGA and their respective copyright holders.
No ownership of the original compositions is claimed.
