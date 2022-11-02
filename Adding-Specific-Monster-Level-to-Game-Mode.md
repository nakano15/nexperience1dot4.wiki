This mod call will allow you to specify a level value to a specific monster, with requirements includded for that.
You will need to provide the id of the game mode you want to add the level info to.
You can find NExperience game mode ids on constants at the top of the main script.
https://github.com/nakano15/nexperience1dot4/blob/main/nexperience1dot4.cs

The arguments are as follow:<br>
`"AddMonsterLevel", string GameModeID, int or int[] MobID, int Level, bool CountsTowardCap = true, Func<bool> Requirement = null`<br>
The first argument is the command id. Necessary for the mod to know what you want to do.<br>
The second argument is the id of the game mode. It is necessary to provide it, so the mod knows where to add the monster info to.<br>
The third argument is reserved for the id or ids of the monster. If it's just one monster, simply provide its normal value there. If it's multiple, provide an array with the id of the monsters.<br>
The fourth argument is the Level. This will set the level of the monster when its generated, and the requirement for it is met.<br>
The fifth argument is a flag that tells if this monster entry also counts towards the level cap. If it's set to true, and the level of the monster passes the current level cap of the game mode, the level cap will be rised to this monster levle.<br>
The sixth argument is a function that returns a boolean. It is used for requirement for this to be met. If the boolean return true, this level cap rule will be under effect.<br>

Do notice that the order which levels are checked are from lowest to highest, so higher possible monster levels will override the lower possible monster level. That means that if I make zombies have level 50 on hardmode, but also made them be level 7 on pre-hardmode, they zombies will always be level 50 on hardmode.

`NExperience.Call("AddMonsterLevel, "nterraregularrpg", 22, 999);` //Sets the Guide to level 999 on Regular RPG Mode<br>
`NExperience.Call("AddMonsterLevel, "nterraregularrpg", 1, 5);` //Sets Blue Slime to level 5.<br>
`NExperience.Call("AddMonsterLevel, "nterraregularrpg", new int[]{ 26, 27, 28, 29 }, 65);` //Sets Goblin Peon, Goblin Thief, Goblin Warrior and Goblin Sorcerer to level 65.<br>
`NExperience.Call("AddMonsterLevel, "nterraregularrpg", 68, 1, false, delegate() { return !Main.hardMode; });` //Sets Dungeon Guardian level to 1 on Pre Hardmode, and doesn't make it count towards level cap.<br>
`NExperience.Call("AddMonsterLevel, "nterraregularrpg",50, 300, true, delegate() { return NPC.downedQueenSlime; });` //Sets King Slime level to 300 hundred if Queen Slime has been defeated before. This level affects the game mode level cap.

The mod call will return true if the command is successfull.