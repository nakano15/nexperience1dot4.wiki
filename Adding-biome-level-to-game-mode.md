This one is slightly complicated, since the command has 2 variants.

This command will add a custom biome to a specified game mode, with night levels being optional.

The command without night level is as follow:<br>
`"AddBiomeLevel", string GameModeID, string BiomeName, int MinimumLevel, int MaximumLevel, Func<Player, bool> Requirement, bool CountsTowardLevelCap`<br>
The first argument is the command id, which is necessary for the mod to know what you want to do.<br>
The second argument is the game mode id which this will be inserted on.<br>
The third argument is the name of the biome. This is used when displaying the game mode name. Of course, you are allowed to use spaces.<br>
The fourth argument is the biome minimum level in the level range of the biome, used to give level values to the monsters that spawn in it.<br>
The fifth argument is the biome maximum level in the level range of the biome, used to give level values to the monsters that spawn in it.<br>
The sixth argument is the requirement for this biome to trigger. The method refered by this must have a Player object as an argument, and return `true` if should be under effect, or `false` if shouldn't.<br>
The seventh argument is to tell if this biome will affect the game mode level cap. If it's true and the maximum level of the biome passes the game mode level cap, the level cap will be increased to biome cap.<br>

The following is the same command as above, but with night levels includded.<br>
`"AddBiomeLevel", string GameModeID, string BiomeName, int MinimumLevel, int MaximumLevel, int NightMinimumLevel, int NightMaximumLevel, Func<Player, bool> Requirement, bool CountsTowardLevelCap`<br>
Self explanatory. Night levels will only be under effect at night. If you use the command before this one, the night level will be the same as the day level.

The order at which the mod will set the currently active biome, is by using the highest level biome taken whose requirement has been met.

`NExperience.Call("AddBiomeLevel", "nterraregularrpg", "Death", 32767, 99999, delegate(Player player) { return player.ZoneDungeon && !NPC.downedBoss3; }, false);` //Triggers the biome "Death" with level range between 32767 and 99999, if the player enters the Dungeon without Skeletron killed
`NExperience.Call("AddBiomeLevel", "nterraregularrpg", "I can't see!", 10, 15, delegate(Player player) { return !Main.dayTime; }, true);` //Triggers the biome "I can't see" with level range between 10 and 15, when it's night.
`NExperience.Call("AddBiomeLevel", "nterraregularrpg", "Fear the Night", 1, 10, 100, 110, delegate(Player player) { return true; }, true);` //Whenever there's no higher level biome, it will trigger "Fear the Night" biome with level 1~10 during the day, and level 100~110 during the night.