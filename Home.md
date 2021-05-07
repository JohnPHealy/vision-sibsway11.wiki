Vision (2d game)

What I did:
- brainstormed some ideas (props, player abilities, theme, concept, assets) that I would apply to my game.
- looked up some assets in Unity asset store that i would best suit my level.
- did some rough sketches of the layout of the level.



My game:
- Its a 2d side scrolling platform game where players control the character "Mask dude".
- main actions of the game are moving, jumping, crouching, looting/collecting.
- player emits light (it will be a dark level and the player will be surrounded with a light glow)
- player can collect coins lying around.
- the spikes and acid pools cause damage to the player when they fall/jump on it.
- the moving platforms move automatically from side to side, up and down or can both. When the player stands on the platform, they stay still while the platform moves underneath. They are used to get the player from one place to another.

Camera: 
 The player will be able to move the usual right and left. The camera follows the player each time they move. The most basic camera in 2d games is the horizontal position-locking camera, so as the player moves, the camera follows her only on the x-axis and if the player moves slowly, the camera works on both axis. When the player moves vertically frequently but at high speed, here the camera doesn’t follow the player but an invisible box that traps the player within its imaginary boundaries. So when the player moves, they pushe the box from inside where the camera follows the trap instead of the player. 
It is used as an imaginary barriers to decide when to move the camera, so if you are trying to move outside of these barriers, the camera begins following the character but when you turn around and move in the opposite direction, the player moves a little bit before the camera starts to move. When player jumps/moves horizontally, the camera allows her to move within the camera window and without scrolling and the player would move freely but as you touch the edge of the window, it starts pulling the camera with it. 


Feedbacks:
I playtested my game on the 19th of April and got some feedbacks from my classmates.

- "level design looks really nice".
- "the props used (especially the wheelbarrow, hay and the scarecrow) suits the game very well".
- "this is a fun yet a tricky game!".

Issues and how I fixed them:
- player was not able to jump on the moving platforms, I had to remove platform catcher component and change the platform layer to ground.
- had errors in some of scripts so I had to check each line of my code.
- I couldn't get the point light to appear around the player, I had to increase the intensity.
- I couldn't get the acid pools to work (player respawn) so I had make a new script.

Rough designs/sketches of layout of the level:
https://aggie.io/xwdgnxc9ri

Link to itch:
https://sibz.itch.io/vision-game


After I built my game and uploaded on itch, my acid pool asset broke and I wasnt sure if it was to do with Unity itself.


Assets I used from Unity asset store:
https://assetstore.unity.com/packages/2d/textures-materials/nature/alien-tile-set-116827 
https://assetstore.unity.com/packages/2d/environments/pixel-art-platformer-village-props-166114
https://assetstore.unity.com/packages/essentials/tutorial-projects/2d-game-kit-107098

