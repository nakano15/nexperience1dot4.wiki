This will require you to have the mod dll extracted, and reference it on your script editor (if you use one like visual studio code), and also a modReference to nexperience1dor4.

If you don't know how to extract the mod dll, open your tModLoader, then go on Workshop > Manage Mods, then click the More Info (?) button on N Experience mod. After that, click "Extract" button.<br>
After clicking it, the mod loader will open the folder with the extraction result, containing a "nexperience1dot4.dll".<br>
Add that dll as reference on your script editor, to have access to N Experience codes.

You will need to find out how to add assembly references to your code editor.

To create a custom game mode, create a script file for it. On top of it, add `using nexperience1dot4;` to have easier access to the mod codes.<br>
Upon creating a class, make it extend `GameModeBase`. That will allow you to begin setting up the game mode.<br>
`public class MyCustomGameMode : GameModeBase`
`{`
`}`

There, you can make use of the mod overrides to flesh out your game modes.<br>
You can use as example for making your game modes the existing game modes on the mod.<br>
Gladly, I believe I managed to make the variables well described.<br>
https://github.com/nakano15/nexperience1dot4/tree/main/Game%20Modes

Once you have your game mode setup, make use of the following Mod.Call to add the custom game mode to the mod.<br>
`"AddGameMode", string GameModeID, GameModeBase GameMode`<br>
The first argument is the command name, so the mod knows what you want to do.<br>
The second argument is the game mode id. It's a unique id that is used to find out your game mode. Make an ID that is simple and unique.<br>
The third argument you provide an object you created of your custom game mode. You may create a new object of the game mode upon making the mod call.<br>
`NExperience.Call("AddGameMode", "mycustomgamemode", new MyCustomGameMode());`

If everything goes well, the call will return a boolean with the value `true`.