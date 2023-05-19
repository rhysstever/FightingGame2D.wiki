# Importing the Sprite Sheet
* Save the sprite sheet to the `Images` folder
* Open the sprite sheet in its new location

## Sprite Sheet Settings
* Texture Type --> Sprite (2D and UI)
* Sprite Mode --> Multiple
* Pixels Per Unit -->`16
* Wrap Mode --> Clamp
* Filter Mode --> Point (no filter)
* Compression --> None
* Apply changes
* Slice the sprite sheet using the `Sprite Editor`

# Creating the Animation
* Select the object in the Scene
* In the `Animation Panel`, click `Create` and save the new (but as of now empty) animation to the `Animations` folder
* Open to the sprite sheet in the `Project Panel`, then group select and drag all sprites onto the Animation Panel
* If the animation loops at a certain rate, set `Samples` to a frame rate (usually 60) and change the duration by scaling all of the sprites
* If the animation does not loop, set the `Samples` to the number of sprites

# Hooking it up to the Animation Controller
* Delete the newly created animation controller (is usually in the same folder where the animation was saved)
* Open the corresponding character's controller in the `Animator Panel` and drag in the new animation
* Connect the new animation to existing animations with transitions
  * Disable `Has Exit Time` and `Fixed Duration`
  * Zero (0) out `Transition Duration` and `Transition Offset`
  * Set the conditions for the transition to occur