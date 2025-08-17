Ammo for the Glock pistol.

# Keyvalues
 - Name - Name of this entity.
 - Target - And entity to trigger when the player walks over/picks up the item.
 - KillTarget - An entity that will be killed when this entity is picked up/walked over.
 - Delay before trigger - How long until the target/killtarget is triggered.
 - Render Mode - See [[Shared Keyvalues|Entity Guide#shared-keyvalues]] for more information.
 - Render FX - See [[Shared Keyvalues|Entity Guide#shared-keyvalues]] for more information.
 - FX Amount (1 - 255) - Degree of transparency for blended rendermodes.
 - FX Color (R G B) - The color to be applied, doesn't work on this type of entity.
 - Visibility Distance - The distance at which the item will remain visible.
   
# Spawn flags
  - Not in deathmatch - This entity will not be present in multiplayer.
  - No Pickup Notifications - There will be no sounds, HUD notifications played when this item is picked up by the player. It will just be silently add to their inventory.
  - Trigger Only on Pickup - The entity will only trigger it's target when the player actually picks up the item, otherwise the target is not triggered if the player walks over the item.
# Relevant Pages
[[Entity Guide]]