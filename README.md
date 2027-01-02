# Noklef's New Vegas Fixup Emporium

My personal fixes for FNV / TTW. I started turning small `.esp` plugins into JIP LN NVSE scripts because I wanted the mods without burning plugin slots on stuff a runtime script could do. A few fixes still make sense as ESPs, so those go here too.

I'm keeping these here on GitHub. If any of the original mod authors want to use them, they're more than welcome to!

## Mod categories

### ESPless

Mods in [mods/espless](mods/espless) replace the original mod completely.

| Folder | Original mod | Also needs |
| --- | --- | --- |
| [Longer Weather Transitions - ESPless](mods/espless/Longer%20Weather%20Transitions%20-%20ESPless) | [Longer Weather Transitions](https://www.nexusmods.com/newvegas/mods/77205) (`Longer Weather Transitions.esp`) | - |
| [JIP Improved Recipe Menu - ESPless](mods/espless/JIP%20Improved%20Recipe%20Menu%20-%20ESPless) | [JIP Improved Recipe Menu](https://www.nexusmods.com/newvegas/mods/59638) (`JIP Improved Recipe Menu.esp`) | - |
| [No Random Hellfire Spawns - ESPless](mods/espless/No%20Random%20Hellfire%20Spawns%20-%20ESPless) | [No Random Hellfire Spawns](https://www.nexusmods.com/newvegas/mods/71671) (`NoRandomHellfireSpawns.esp`) | TTW, JohnnyGuitar NVSE |
| [TTW - Reduced Super Mutant Overlords - ESPless](mods/espless/TTW%20-%20Reduced%20Super%20Mutant%20Overlords%20-%20ESPless) | [TTW - Reduced Super Mutant Overlords](https://www.nexusmods.com/newvegas/mods/92643) (`TTW - Reduced Super Mutant Overlords.esp`) | TTW, JohnnyGuitar NVSE |

### ESPless patches

Mods in [mods/espless-patches](mods/espless-patches) replace the original ESP. Keep the original mod enabled for its assets and untick the ESP listed below.

| Folder | Original mod | ESP to untick | Also needs |
| --- | --- | --- | --- |
| [Project Reality Footsteps FNV TTW - ESPless patch](mods/espless-patches/Project%20Reality%20Footsteps%20FNV%20TTW%20-%20ESPless%20patch) | [Project Reality Footsteps](https://www.nexusmods.com/newvegas/mods/68430), FNV main file. Disable the separate TTW file. | `Project Reality Footsteps.esp` | JohnnyGuitar NVSE |
| [Sierra Madre Vending Machine Codes - Glowing - ESPless patch](mods/espless-patches/Sierra%20Madre%20Vending%20Machine%20Codes%20-%20Glowing%20-%20ESPless%20patch) | ["Optional Passcard" file](https://www.nexusmods.com/newvegas/mods/84080) | `MadrePass.esp` | Dead Money, JohnnyGuitar NVSE |
| [Immersive Pickup Sounds Remastered FNV TTW - ESPless patch](mods/espless-patches/Immersive%20Pickup%20Sounds%20Remastered%20FNV%20TTW%20-%20ESPless%20patch) | [Immersive Pickup Sound - Remastered](https://www.nexusmods.com/newvegas/mods/61815). Disable the separate [TTW patch](https://www.nexusmods.com/newvegas/mods/89062). | `ImmersivePickupSoundsRemastered.esp` | JohnnyGuitar NVSE |
| [Animated Terminal Screen Savers TTW - ESPless patch](mods/espless-patches/Animated%20Terminal%20Screen%20Savers%20TTW%20-%20ESPless%20patch) | [Animated Terminal Screen Savers TTW](https://www.nexusmods.com/newvegas/mods/66536) | `AnimatedTerminalScreenSavers.esp` | TTW, JohnnyGuitar NVSE |
| [Kyu's Ballistics Fixed - TTW - ESPless patch](mods/espless-patches/Kyu%27s%20Ballistics%20Fixed%20-%20TTW%20-%20ESPless%20patch) | [Kyu's Ballistics Fixed - TTW](https://www.nexusmods.com/newvegas/mods/84939) | `Kyu_Ballistics_TTW.esp` | TTW, JohnnyGuitar NVSE |
| [Bullet Trails - ESPless patch](mods/espless-patches/Bullet%20Trails%20-%20ESPless%20patch) | [Bullet Trails](https://www.nexusmods.com/newvegas/mods/75122). Let the patch overwrite its script. | `BulletTrails.esp` | JohnnyGuitar NVSE, lStewieAl's Tweaks 7.55 or later |
| [Rangers Don't Share Gloves - Type 4 - ESPless patch](mods/espless-patches/Rangers%20Don%27t%20Share%20Gloves%20-%20Type%204%20-%20ESPless%20patch) | [Rangers Don't Share Gloves](https://www.nexusmods.com/newvegas/mods/94437) | `Rangers Don't Share Gloves.esp` | JohnnyGuitar NVSE |
| [P6 - Rad Suits - ESPless patch](mods/espless-patches/P6%20-%20Rad%20Suits%20-%20ESPless%20patch) | [P6 - Rad Suits](https://www.nexusmods.com/newvegas/mods/94212). Let the patch overwrite its script. | `P6 - Rad Suits.esp` | JohnnyGuitar NVSE |
| [AWO - LMG - ESPless patch](mods/espless-patches/AWO%20-%20LMG%20-%20ESPless%20patch) | [AWO - LMG](https://www.nexusmods.com/newvegas/mods/91820) | `AWO LMG - 3rdPerson Sound.esp` | JohnnyGuitar NVSE |
| [Unique Think Tank Members - ESPless patch](mods/espless-patches/Unique%20Think%20Tank%20Members%20-%20ESPless%20patch) | [Unique Think Tank Members](https://www.nexusmods.com/newvegas/mods/70891) | `UniqueThinkTank.esp` | Old World Blues, JohnnyGuitar NVSE |
| [Vault 34 Ghouls have Vault Suits - ESPless patch](mods/espless-patches/Vault%2034%20Ghouls%20have%20Vault%20Suits%20-%20ESPless%20patch) | [Vault 34 Ghouls have Vault Suits](https://www.nexusmods.com/newvegas/mods/75201) | `Vault34GhoulVaultSuits.esp` | JohnnyGuitar NVSE |

### ESP-based fixes

These fixes still need their ESP enabled.

- [Death Throes - Fixed](mods/esp-fixes/Death%20Throes%20-%20Fixed%20-%20patch/README.md)

## Credits

The original mods belong to their authors.
