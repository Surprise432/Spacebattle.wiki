# **Spacebattle Plugin**
## Features:
### Items:
<p><strong>Raw Shield Crystal</strong><br>
-spawns when player steps on an iron pressure plate that is set as a shield crystal spawner, if possible. </p>
<p><strong>Refined Shield Crystal</strong><br>
-is created when a <code>Raw Shield Crystal</code> is dropped on a pressure plate marked with the <code>/shields addconverter</code> command. </p>
<p><strong>Charged Shield Crystal</strong><br>
-is created when a <code>Refined Shield Crystal</code> is dropped into any hopper. <br>
-clicking on a shield block uses the crystal and increases the shield power, if possible. </p>
<h3>Commands:</h3>
<p><strong>/shildcristal set &lt;game&gt; &lt;team&gt;</strong><br>
Sets the shield crystal spawner for the given team in the given game to the block you're looking at. </p>
<p><strong>/shildcristal reset &lt;game&gt; &lt;team&gt;</strong><br>
Makes it possible to spawn a new shield crystal for the given team of the given game. </p>
<p><strong>/shields get &lt;game&gt; &lt;team&gt;</strong><br>
gets the locations and values for each shield from the given team of the given game, as well as data about the possibility of spawning a new crystal. </p>
<p><strong>/shields set &lt;front|left|right|back&gt; &lt;game&gt; &lt;team&gt;</strong><br>
Sets the given shield for the given team of the given game to the block you‘re looking at. </p>
<p><strong>/shields hit &lt;front|left|right|back&gt; &lt;game&gt; &lt;team&gt;</strong><br>
Reduces the shield power for the given shield of the given team of the given game, if possible. </p>
<p><strong>/shields addconverter</strong><br>
makes the block you're looking at convert dropped raw shield crystals to charged shield crystals, if the block is a pressure plate. </p>
<p><strong>/shields removeconverter &lt;index&gt;</strong><br>
removes the converter with the given index. </p>
<p><strong>/teleportpad add &lt;position&gt;</strong><br>
adds a teleporter from the block you're looking at to the given position. </p>
<p><strong>/teleportpad remove</strong><br>
removes the teleporter from the block you're looking at. </p>
<p><strong>/spacebattle add &lt;number of teams&gt;</strong><br>
creates a new spacebattle game with the specified number of teams. </p>
<p><strong>/spacebattle remove &lt;index&gt;</strong><br>
removes the spacebattle game with the specified index. </p>
<h3>Mechanics:</h3>
<p>-stepping on a pressure plate that is set as a teleporter will teleport you to the defined destination.</p>
<p>-shield power will be shown as a 3 block column of sea lanterns and cyan glass above the shield block.</p>