Iterate through the RGB values in such a way that they peak out of sync with each other.
This method does not work because a progression around the color wheel requires the colors to top out and bottom out through part of the progression.
<pre>col_red = ((math.sin(math.radians((i/num_materials)*360)))+1)/2
col_grn = ((math.sin(math.radians((i/num_materials)*360)+120))+1)/2
col_blu = ((math.sin(math.radians((i/num_materials)*360)+240))+1)/2</pre>
        
Iterate through the hue values using sinusoidal progression.
<pre>This method does not work because the circularity of the progression is already built into the color wheel; a linear progression is enough to make a smooth sequence of colors.
col_hue = ((math.sin(math.radians((i/num_materials)*360)))+1)/2</pre>