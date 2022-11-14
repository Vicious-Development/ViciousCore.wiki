# Preface
Because Vanilla Minecraft is so basic, the original GUI system was very bare bones, in fact it still is. Lets look at the furnace GUI for example. The way the original devs went about creating the furnace GUI was they:
1. Created the background image: including the arrow and the slots.
2. Created the slots in code, based on their positioning in the image.
3. Created the progress arrow in code, based on the positioning of the arrow in the image.

The problem with the way they went about doing this is that every component of the GUI is dependent on the background image which means that the GUI's slots and progress arrow will not move with the background unless they are individually moved in the code with it. Of course, the furnace GUI was never meant to move in the first place but due to the way the devs thought about designing the GUI, Mojang never developed a solid framework for the future that would allow such creativity. Our goal is to solve that problem.

# Relative Rendering
Lets say we wanted to make the furnace GUI draggable, to do this we need to make sure that the progress arrow and slots stay in the same position relative to the background. The math for this is simple. We just need to calculate the progress arrow's position on the GUI background, rather than the screen. Solution: Rebuild the furnace from the ground up using a new GUI supporting relative rendering.