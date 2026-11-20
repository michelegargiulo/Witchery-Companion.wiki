<html><body>
<!--StartFragment--><html><head></head><body><h1>Introduction</h1>
<p>The CraftTweaker integration for Coven Quests allows modpack makers to change how Coven Witches offer their quests, and to add quests of their own, with their logic written in ZenScript:</p>
<ul>
<li>Decide at which <strong>levels</strong> (witches already in the player's coven) each quest is offered, how likely it is (<strong>weight</strong>), and what the player must have done (<strong>requirements</strong>: a familiar, an infusion, a skill, a curse...)</li>
<li>Add <strong>custom quests</strong>: bring some items, or any task that a script can check</li>
<li>Tell the player what a quest needs, with a <strong>not interested</strong> message</li>
</ul>
<p>See the API - Custom Coven Quests page for how the witches work (levels, weights, how a quest is checked, when a witch forgets her quest).</p>
<h2>Requirements</h2>
<ul>
<li><code>"CraftTweaker Integration - Enable Coven Quests"=true</code> (default, needs a restart)</li>
<li><code>"Coven Witch - Tweak Dynamic Quests"=true</code> (default)</li>
</ul>
<p>If the first one is false, every call of this page is ignored and a warning is written in the CraftTweaker log.</p>
<h2>Important notes</h2>
<ul>
<li>Without scripts the witches work like in Witchery: all quests, at every level, same chance, only for players with an active familiar.</li>
<li>Statements run in order. <code>CovenQuests.removeAll()</code> must come before the <code>setEntry</code> and <code>create</code> calls that follow it.</li>
<li>Register everything at the start of the game (any script of the default loader). Nothing is added until <code>register()</code> is called on a builder.</li>
<li>Errors (an invalid id, a weight of 0, a minimum level above the maximum...) are written in the CraftTweaker log, and the quest or entry is not added. Ids are <code>namespace:name</code>, with <code>a-z 0-9 _ . -</code> only.</li>
<li>A script that fails while a witch runs it (<code>setOnAccept</code>, <code>setOnCheck</code>) does not crash the game: the error is written in the log and the witch behaves as if the script had not answered.</li>
</ul>
<h1>Quests of W:R</h1>
<p>Every quest of W:R, and every custom one, has an <em>entry</em>. Use <code>setEntry</code> to change it. The quests of W:R are:</p>

Id | Task
-- | --
witchery:get_bones | Bring 30 bones
witchery:get_demon_heart | Bring a Demon Heart
witchery:make_crystal_ball | Bring a Crystal Ball
witchery:make_grotesque_brew | Bring 5 Grotesque Brews
witchery:make_necromantic_stone | Bring a Necromantic Stone
witchery:fight_spider | Defeat the witch's spider and bring its Spider Eye
witchery:fight_zombie | Defeat the witch's zombie and bring its Rotten Flesh


<p>If the check function does not answer, item quests take the items the witch needs from the item in the hand (as many as the player holds, up to what is needed) and complete when she has them all, like the quests of W:R; progress quests are not finished. In creative mode nothing is taken and an item quest completes at once.</p>
<h2>Examples</h2>
<p>An item quest: five gold ingots, handed in as many times as needed, for covens of 2 to 4 witches, for players infused with light.</p>
<pre><code>CovenQuests.create("bring_gold")
    .setItem(&lt;minecraft:gold_ingot&gt; * 5)
    .setLevels(2, 4)
    .setWeight(3)
    .requireInfusion("light", 10)
    .setNotInterestedMessage("&lt;%s&gt; Come back infused with light, and I will have a task for you.")
    .setOfferText("Bring me 5 gold ingots, speak to me again if you accept!")
    .setProgressText("{remaining} more to go, {player}.")
    .setCompleteText("Gold! I am yours.")
    .register();
</code></pre>
<p>A progress quest: complete when the player has gained enough experience (an empty hand is fine).</p>
<pre><code>CovenQuests.create("experienced")
    .setProgressQuest()
    .setLevels(0, 1)
    .noRequirements()
    .setOfferText("Come back when you have gained some experience.")
    .setOnCheck(function(ctx as QuestContext) {
        if (ctx.player.xp &gt;= 10) {
            ctx.complete();
        } else {
            ctx.setMessage("Not yet, {player}.");
            ctx.notFinished();
        }
    })
    .register();
</code></pre>
<p>A progress quest with partial hand-in: three apples, in several trips.</p>
<pre><code>CovenQuests.create("apples")
    .setProgressQuest()
    .setItemsNeeded(3)
    .setOnCheck(function(ctx as QuestContext) {
        if (!isNull(ctx.stack) &amp;&amp; ctx.stack.definition.id == "minecraft:apple") {
            if (ctx.stack.amount &gt;= ctx.itemsNeeded) {
                ctx.complete(ctx.itemsNeeded);    // takes only what the witch still needs
            } else {
                ctx.progress(ctx.stack.amount);   // takes what the player holds
            }
        } else {
            ctx.notFinished();
        }
    })
    .register();
</code></pre>
<p>A quest that chains on another: needs <code>bring_gold</code> to be completed first.</p>
<pre><code>CovenQuests.create("second_task")
    .setItem(&lt;minecraft:diamond&gt;)
    .requirePreviousQuest("witcherycompanion:bring_gold")
    .setNotInterestedMessage("&lt;%s&gt; Finish the task of my first sister before you ask me.")
    .register();
</code></pre>
<h1>Testing tools</h1>
<ul>
<li><strong>Creative Medallion, Coven tab</strong>: sets the size of your coven with a <code>-</code> / <code>+</code> widget, ignoring every requirement</li>
<li><code>/witcherycoven &lt;player&gt; quests</code>: for every quest, its levels and weight, whether the player is at that level, and what each requirement says about the player. Use it when a quest is not offered</li>
<li><code>/witcheryskill &lt;player&gt; get | bottling|throwing set|add &lt;value&gt;</code>: reads and sets the bottling and throwing skill (0 to 100; <code>max</code> and <code>empty</code> also work with <code>set</code>)</li>
<li><code>/witcheryprogress &lt;player&gt; list | has | lock | unlock | reset</code>: the progress secrets, like <code>coven_size/3</code> and <code>dimensions/spirit_world</code></li>
</ul></body></html><!--EndFragment-->
</body>
</html>