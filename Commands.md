<html><body>
<!--StartFragment--><html><head></head><body><h1>Introduction</h1>
<p>Witchery: Companion adds four commands. They are meant for <strong>testing and for server admins</strong>: they let you read and change things that Witchery: Resurrected only changes slowly by playing (blood, skills), the progress that unlocks Patchouli pages*, and they explain why a Coven Witch does or does not offer a quest.</p>

*NOTE: Patchouli integration will be split from Witchery: Companion and into another mod. Check your version to see if this is still relevant to you.
Progress API still remains in Witchery: Companion

Command | What it does
-- | --
/witcheryprogress | Reads, unlocks and locks the progress secrets of a player (the ones that unlock book pages)
/witcheryblood | [from v0.38.0-beta] Reads and sets the blood of a vampire
/witcheryskill | [from v0.38.0-beta] Reads and sets the bottling skill and the throwing skill
/witcherycoven | [from v0.38.0-beta] Explains what the Coven Witches would offer to a player, and why


<p>The bottling skill can be a requirement of a coven quest (see the Coven Quests pages), which makes this command handy to test them.</p>
<h2>Examples</h2>
<pre><code>/witcheryskill Steve get
/witcheryskill Steve bottling set 50
/witcheryskill Steve bottling add -20
/witcheryskill Steve throwing set max
/witcheryskill Steve throwing set empty
</code></pre>
<h2>Notes</h2>
<ul>
<li><code>get</code> prints the value that is stored for the player. With <code>Common - Fix Throwing Skill</code> enabled, the throwing skill that Witchery stores is the real one (without the fix Witchery's own getter returns the bottling skill)</li>
<li>With that same option enabled, the throwing skill is <strong>not</strong> restored when the player's data is loaded, so it starts again from 0 in every game session</li>
</ul>
<h1>/witcherycoven</h1>
<p>Explains what the Coven Witches would do with a player <strong>right now</strong>. It uses exactly the checks the witches use, so it is the quickest way to find out why a quest is, or is not, offered.</p>
<pre><code>/witcherycoven &lt;player&gt; quests
</code></pre>
<p>It prints, for every quest of the coven registry (the ones of Witchery: Resurrected and the custom ones):</p>
<ul>
<li>the <strong>levels</strong> at which the quest is offered and its <strong>weight</strong>. <code>(default entry)</code> means that nobody changed it, so the quest works like in Witchery</li>
<li>if the quest is not offered at the level of the player (the number of witches in the player's coven): <code>-&gt; not at this level</code></li>
<li>if it was removed: <code>not offered (removed)</code></li>
<li>for the quests offered at the player's level, each <strong>requirement</strong>, with <code>OK</code> or <code>NO</code> and what the player has: the familiar they have summoned, their infusion and its power, their skills, the level of their curses...</li>
<li>the last line says which quests a witch could offer now (all the requirements met), or that she would offer none</li>
</ul>
<h2>Example</h2>
<pre><code>Steve: coven size 1 (this is the level of the quest), maximum size 6
  witchery:get_bones: levels 0 to 5, weight 1 (default entry)
      NO  familiar | no active familiar
  mypack:bring_gold: levels 2 to 4, weight 3 -&gt; not at this level
  mypack:experienced: levels 0 to 1, weight 1
      no requirements
A witch could offer: [mypack:experienced]
</code></pre>
<h2>Notes</h2>
<ul>
<li>A familiar counts only if it is <strong>summoned</strong>: a familiar the player has but did not call does not count, and the command says <code>no active familiar</code></li>
<li>The kind of familiar, and the infusion, are printed with the ids that you must use in the requirements: <code>active familiar: witchery:owl</code>, <code>infusion witchery:light, power 200</code></li>
<li>The command only reads: it never changes the player or the witches</li>
</ul>
<h1>Related options</h1>
<p>Witchery: Companion also changes how the vanilla <code>/locate</code> command works, but it does not add a command for that: <code>Commands - Less Invasive Locate Command</code> (default true, needs a restart) stops Witchery from replacing <code>/locate</code> and changes the vanilla one instead, for better compatibility with other mods.</p>
<p>Other tools that go with these commands:</p>
<ul>
<li><strong>Creative Medallion, Coven tab</strong>: sets the size of the player's coven with a <code>-</code> / <code>+</code> widget (<code>Creative Medallion - Tweak Coven Size Tab</code>)</li>
<li>The Creative Medallion also sets the infusion, the curses and the familiar of the player, which is what the requirements of the coven quests look at</li>
</ul></body></html><!--EndFragment-->
</body>
</html>