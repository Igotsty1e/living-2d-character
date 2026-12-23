# Cutting (Python and Pillow, the agent writes the scripts)

1. **Key.** Pixels close to `#FF00FF` become transparent. Remove the pink glow at the edges: return a pink rim on light
   hair and clothes to the colour of its neighbours.
2. **Frames.** Every picture goes into a frame of one size (512×512, and 1024×1024 for big portraits) with room above
   the head for hair. The bottom of the figure sits on the bottom edge. Save each part as the **full frame** with the
   part in its place: the code then draws every layer over the same mesh and never positions anything.
3. **Marks by hand, on a grid.** Draw the frames enlarged with a grid and coordinates and read off the eyes, the mouth,
   the chin, the line where the clothes begin and the shoulder points. Searching by colour fails: freckles, stubble and
   strands change from frame to frame. Every character gets their own marks, never another one's.
4. **Hair on the bald head.** Draw it behind the head, and above the brow line over it as well: then the side locks go
   behind the ears. Under the inner edge lay a narrow strip of a darker hair tone so the background does not shine
   through; look at it enlarged, a flat strip reads as a headband. Do not stretch the hair to fit the head.
5. **The mouth layer** is a little wider than the zone that was changed, so it covers the corners of the calm mouth. On
   narrow mouths (M, O, OO) paint the calm corners out with the skin around them.
6. **Soft edges:** set the alpha directly (`putalpha`). Pasting with a soft mask onto transparent pixels leaves a dark
   rim.
7. Keep all commands for a character in one script: any fix is then one run.
