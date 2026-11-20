<html><body>
<!--StartFragment--><html><head></head><body><h1>Introduction</h1>
<p>The Coven Quests API allows modders to change how Coven Witches offer their quests, and to add quests of their own, with their own logic:</p>
<ul>
<li><strong>Entries</strong>: for any quest (the ones of Witchery: Resurrected, or custom ones), at which <em>levels</em> it is offered, how likely it is (<em>weight</em>), what the player must meet (<em>requirements</em>) and what the witch says when the player does not meet them (<em>not interested message</em>)</li>
<li><strong>Custom quests</strong>: new quests, either simple (the player hands items to the witch) or fully scripted (the code decides when the task is done)</li>
<li><strong>Events</strong>: the witch posts an event when a quest is accepted and when it is checked, for the quests of W:R too</li>
</ul>
<p>Everything that can be done from Java can also be done from ZenScript, see the CraftTweaker Integration - Custom Coven Quests page.</p>
<h2>Requirements</h2>
<p><code>"Coven Witch - Tweak Dynamic Quests"=true</code> (it is the default). With it set to false W:R handles the quests, custom quests are not added and the events are not posted.</p>
<h2>Configuration</h2>

Option | Default | What it does
-- | -- | --
Coven Witch - Tweak Dynamic Quests | true | Enables everything on this page
Coven Witch - Tweak Max Coven Size | 6 | Maximum number of witches in a coven. Levels go from 0 to this value - 1
Coven Witch - Tweak Reset Quests When A Witch Joins | true | When a witch joins a coven, the other witches that were offering a quest to that player forget it (see below)
Coven Witch - Tweak Fight Quests Peaceful Rerolls | 0 | In Peaceful a fight quest cannot be completed. Number of times a witch picks again when she picks a fight quest (0 = never, as in W:R)
Creative Medallion - Tweak Coven Size Tab | true | Adds a Coven tab to the Creative Medallion, to set the size of the coven (testing)
CraftTweaker Integration - Enable Coven Quests | true | Enables the ZenScript side (needs a restart)


<pre><code class="language-java">@SubscribeEvent
public static void onCheck(CovenQuestCheckEvent event) {
    CovenQuestContext context = event.getContext();
    if (context.getQuestId().equals(new ResourceLocation("witchery", "get_demon_heart"))) {
        // This pack's witches are satisfied with a Blaze Rod too
        if (context.getStack().getItem() == Items.BLAZE_ROD) {
            context.setComplete(1);
        }
    }
}
</code></pre>
<p>Note that for the quests of W:R the event only runs when the item in the hand is one that W:R accepts.</p>
<h1>Changing the quests of W:R</h1>
<pre><code class="language-java">// Quests that nobody gave an entry to keep the default one. These methods change that:
List&lt;String&gt; CovenQuestApi.setEntry(CovenQuestEntry entry)   // replaces the entry of a quest
void CovenQuestApi.removeEntry(ResourceLocation id)           // the quest is not offered anymore
void CovenQuestApi.removeAllEntries()                          // no quest is offered, except the ones that get an entry (or are registered) afterwards
void CovenQuestApi.clear()                                     // forgets everything: custom quests, entries and removals
</code></pre>
<p><code>setEntry</code> returns the problems found; if not empty, the entry was not set. An entry for a quest that does not exist is ignored (and logged when the quests are loaded).</p>
<p>To take the familiar requirement away from every quest of W:R, remove all of them and add them again with the weights you want and no requirement:</p>
<pre><code class="language-java">CovenQuestApi.removeAllEntries();
for (String name : new String[] {"get_bones", "get_demon_heart", "make_crystal_ball", "make_grotesque_brew",
                                 "make_necromantic_stone", "fight_spider", "fight_zombie"}) {
    CovenQuestApi.setEntry(new CovenQuestEntry(new ResourceLocation("witchery", name), 0, 5, 1, Collections.emptyList()));
}
</code></pre>
<h1>Example: a custom quest</h1>
<pre><code class="language-java">CustomCovenQuestDefinition goldQuest = new CustomCovenQuestDefinition(new ResourceLocation("mymod", "bring_gold"))
        .setMode(CustomCovenQuestDefinition.Mode.ITEM)
        .setItemsNeeded(5)
        .setMatcher(stack -&gt; stack.getItem() == Items.GOLD_INGOT)
        .setLevels(2, 4)       // only for covens of 2 to 4 witches
        .setWeight(3)          // three times as likely as a quest with weight 1
        .setRequirements(Collections.singletonList(
                CovenQuestRequirement.infusion(new ResourceLocation("witchery", "light"), 10)))
        .setNotInterestedMessage("&lt;%s&gt; Come back infused with light, and I will have a task for you.")
        .setOfferText("Bring me 5 gold ingots, speak to me again if you accept!")
        .setCompleteText("Gold! I am yours.");

List&lt;String&gt; problems = CovenQuestApi.registerCustomQuest(goldQuest);
problems.forEach(problem -&gt; MyMod.LOGGER.error("bring_gold was not added: " + problem));
</code></pre>
<p>(The witch name is added to the texts by the witch (<code>&lt;Name&gt; text</code>). Placeholders in texts are <code>{remaining}</code> and <code>{player}</code>. <code>%s</code> only works in lang keys and in the not interested message.)</p>
<h1>Example: a progress quest</h1>
<pre><code class="language-java">CustomCovenQuestDefinition levelQuest = new CustomCovenQuestDefinition(new ResourceLocation("mymod", "experienced"))
        .setMode(CustomCovenQuestDefinition.Mode.PROGRESS)   // checked on every right-click, even with an empty hand
        .setLevels(0, 1)
        .setHandler(new CovenQuestHandler() {
            @Override
            public void check(CovenQuestContext context) {
                if (context.getPlayer().experienceLevel &gt;= 10) {
                    context.setComplete();
                } else {
                    context.setMessage("Come back with 10 levels of experience, {player}.");
                    context.setNotFinished();
                }
            }
        });
CovenQuestApi.registerCustomQuest(levelQuest);
</code></pre>
<h1>Testing tools</h1>
<ul>
<li><strong>Creative Medallion, Coven tab</strong>: a <code>-</code> / <code>+</code> widget that sets the size of your coven, ignoring every requirement (no familiar, no quest). The <code>coven_size/&lt;n&gt;</code> secrets up to the size you set are unlocked, the ones above are locked again</li>
<li><code>/witcherycoven &lt;player&gt; quests</code>: for every quest, its levels and weight, whether the player is at that level, and what each requirement says (<code>OK</code> / <code>NO</code> and what the player has)</li>
<li><code>/witcheryskill &lt;player&gt; get | bottling|throwing set|add &lt;value&gt;</code>: reads and sets the bottling and the throwing skill (0 to 100; <code>max</code> and <code>empty</code> also work with <code>set</code>)</li>
<li><code>/witcheryprogress &lt;player&gt; list | has | lock | unlock | reset</code>: the progress secrets, including <code>coven_size/&lt;n&gt;</code></li>
</ul></body></html><!--EndFragment-->
</body>
</html>