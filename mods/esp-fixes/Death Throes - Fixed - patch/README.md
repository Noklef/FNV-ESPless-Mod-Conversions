# Death Throes - Fixed

This patch replaces the Knockdowns ESP from **Dancing Ragdolls Build 2.5**. It keeps the knockdowns and stops the script from repeatedly applying death-nudge effects. The original mod supplies the skeletons and settings.

## Install in MO2

1. Download and enable Red Menace's **Dancing Ragdolls Build 2.5**. [Original downloads](https://www.nexusmods.com/newvegas/mods/81591?tab=files)
2. Install this patch folder as a separate mod and put it below Dancing Ragdolls in MO2's left pane. Both copies use the same ESP filename, so the patch takes priority.
3. In the right pane, enable `AwesomeCripplingEffects2 - Ragdolls - Knockdowns.esp`. If `AwesomeCripplingEffects2 - Ragdolls.esp` is listed, leave it unchecked.

Projectile Forces is optional. Use the author's original download if you want it.

## Why I fixed it

I wanted to keep the knockdowns after two crashes pointed to `aaaBodyPartScript`, one by the Mr. House screen on the Strip and one with a Young Gecko. The script only checked whether the human death-nudge effect was active. That let it keep reapplying the animal and abomination effects while they were already running.

I changed the check in the script and its compiled bytecode to cover all three effects. If any of them is active, the script skips applying another. The exact crash cause is still uncertain.
