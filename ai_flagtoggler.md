This entity controls the spawnflags of an NPC. You can specify whether the flag removed or set, and which  flag to modify.

# Keyvalues
 - Name - Name of this entity.
 - Trigger Mode - The trigger mode determines whether a flag is enabled or disabled.
   - Disable - This flag is removed from the NPC's settings.
   - Enable - This flag will be set for the NPC.
# Spawn flags
 - WaitTillSeen - NPC will not perform any combat behaviors until seen by the player.
 - Gag - The NPC will not play any idle voice lines.
 - NPCClip - NPC will not be able to cross func_npcclip entities.
 - Don't forget enemy player - If player is an enemy, then the NPC will not forget about them over time.
 - Prisoner - This NPC will not be able to attack other NPCs or the player unless shot at first.
 - WaitForScript - The NPC will remain in a frozen state until called by a scripted_sequence.
 - Pre-Disaster - If a friendly NPC, the NPC will not follow the player if used, and will say pre- disaster voice lines.
 - Fade Corpse - If killed, the NPC's corpse will fade out over time.
 - Immortal - This NPC cannot be killed.
 - Don't fall - The NPC will not immediately drop to ground on spawn.
 - Corpse disappears when not seen - The NPC's corpse will vanish when not in the player's view.
 - Don't drop weapon when killed - The NPC will not drop any of their weapons upon death.
 - No pushing by player or others - Other NPCs and the player cannot nudge this NPC to get out of the way.
# Relevant Pages
[[Entity Guide]]