## Pixel Art:

The standard human dimension we'll use is 96px high x 48px wide standing/idling. You are not limited to this, but any pixel art should be intentionally made with these dimensions as a reference.

Pixel art can be exported from Aseprite as a PNG at 100% size, any necessary resizing can be done in engine. Remove any excess canvas space around the sprite before exporting.

## Animation:

### SmackStudio

Character Sprites can be animated using SmackStudio. The Sprite can then be recolored to create additional variants of the same enemy. We will need to decide on some basic animations for each set of enemies to use. 

Once you have SmackStudio set up and your Sprite ready, you will need to import the sprite, then create and edit its bones as per the below video:

https://www.youtube.com/watch?v=A94-b6yDR4g

Be sure to check how the front and back of the sprite look before proceeding to create bones. SmackStudio has basic editing capabilities to fix any awkward looking parts of the new back part of the sprite.

Once the bones are in place, you can bring the rig into the animation editor and begin keyframing animations. You create these animations on button inputs/actions for the SmackStudio game, so it can be handy to have a way to keep track of what each animation is, and disabling button inputs that you haven't created an animation for. Whenever ready, you can export all animations as a spritesheet from SmackStudio. The spritesheet will be named after the button input/action, so it would be best to rename it a fitting name for the animation instead.

### Aseprite

If you are creating background sprites to be used as scenery throughout the game, you can use the animation tools available in Aseprite to add some flair with a small animation over a few frames.

It should be noted we probably shouldn't do this with too many scenery pieces, as too much movement in a still scene like a fight could make it seem cluttered or distracting.