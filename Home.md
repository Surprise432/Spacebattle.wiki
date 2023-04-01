# **Spacebattle Plugin**
## Features:
### Items:
<p><code><strong>Raw Shield Crystal</strong></code><br>
-spawns when player steps on an iron pressure plate that is set as a shield crystal spawner, if possible. </p>
<p><code><strong>Refined Shield Crystal</strong></code><br>
-is created when a <code>Raw Shield Crystal</code> is dropped on a pressure plate marked with the <code>/shields addconverter</code> command. </p>
<p><code><strong>Charged Shield Crystal</code></code><br>
-is created when a <code>Refined Shield Crystal</code> is dropped into any hopper. <br>
-clicking on a shield block uses the crystal and increases the shield power, if possible. </p>
<h3>Commands:</h3>
<p><code><strong>/shildcristal set &lt;game&gt; &lt;team&gt;</strong></code><br>
Sets the shield crystal spawner for the given team in the given game to the block you're looking at. </p>
<p><code><strong>/shildcristal reset &lt;game&gt; &lt;team&gt;</strong></code><br>
Makes it possible to spawn a new shield crystal for the given team of the given game. </p>
<p><code><strong>/shields get &lt;game&gt; &lt;team&gt;</strong></code><br>
gets the locations and values for each shield from the given team of the given game, as well as data about the possibility of spawning a new crystal. </p>
<p><code><strong>/shields set &lt;front|left|right|back&gt; &lt;game&gt; &lt;team&gt;</strong></code><br>
Sets the given shield for the given team of the given game to the block you‘re looking at. </p>
<p><code><strong>/shields hit &lt;front|left|right|back&gt; &lt;game&gt; &lt;team&gt;</strong></code><br>
Reduces the shield power for the given shield of the given team of the given game, if possible. </p>
<p><code><strong>/shields addconverter</strong></code><br>
makes the block you're looking at convert dropped raw shield crystals to charged shield crystals, if the block is a pressure plate. </p>
<p><code><strong>/shields removeconverter &lt;index&gt;</strong></code><br>
removes the converter with the given index. </p>
<p><code><strong>/teleportpad add &lt;position&gt;</strong></code><br>
adds a teleporter from the block you're looking at to the given position. </p>
<p><code><strong>/teleportpad remove</strong></code><br>
removes the teleporter from the block you're looking at. </p>
<h3>Mechanics:</h3>
<p>-stepping on a pressure plate that is set as a teleporter will teleport you to the defined destination.</p>
<p>-shield power will be shown as a 3 block column of sea lanterns and cyan glass above the shield block.</p>