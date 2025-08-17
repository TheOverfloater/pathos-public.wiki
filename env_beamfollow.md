This entity allows you to attach a beam to another entity that will follow this entity, leaving a fading trail along it's path. The trails will fade out over the time specified in the entity one after the other, from back to the current position. Once all active segments have faded out, the beam effect is removed completely.

# Keyvalues
 - Name - Name of this entity.
 - Target - Target entity to follow.
 - Render Color - Color of the beam effect.
 - Brightness - Brightness of the beam, where 0 is completely transparent and 255 is fully bright.
 - Duration - The lifetime of each individual segment. Segments fade out completely after this time.
 - Beam width - Width of the beam created.
 - Sprite - Sprite to use for the beam trail effect.
 - Attachment - If the target entity is a VBM type entity, then if you specify a non-zero attachment, 
   the beam will follow that attachment on the entity.