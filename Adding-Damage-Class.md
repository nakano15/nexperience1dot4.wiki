This Mod Call command allows you to add your mod damage class to the mod, and make it be recognized as another damage class.
It uses 3 arguments.<br>
`"AddDamageClass", DamageClass MyDamageClass, byte ToCountAs`<br>
The first argument is the name of the command. It is necessary to provide it to let the mod know what kind of command you're trying to use.<br>
The second argument is the damage class you want to add to the database. Provide it the custom damage class you made on your mod.<br>
The third argument is a byte value which is related to a damage type.<br>
The byte values are as follow:<br>
* 0 = Melee
* 1 = Ranged
* 2 = Magic
* 3 = Summon
* 255 = Generic

Let's say that I have "NExperience" as the object reference of N Experience mod.<br>
To add a custom damage class I made as Summon damage, I would need to write this:<br>
`NExperience.Call("AddDamageClass", MyCustomDamageClass, 3);`

If everything goes well, it will return a boolean with the value 'true'.