# Build a village (how to)

The three "Example" generators in this folder are the parts of a village: a village, its buildings and their owners. Each one works on its own with @ (try **@ExampleVillage**). Change their words and the village changes too.

With the **Templater** plugin you can build a whole village as linked notes in one go: a village note, three buildings and an owner for each, in a new folder under "Villages". The village's wealth and main race are passed into every building and owner, so they match.

The Templater script is on the plugin's wiki, with step-by-step instructions: https://github.com/Gregory-Jagermeister/TTRPG-Content-Generator/wiki/Build-a-village

It asks the plugin for each part with `generateData`, which gives back the text and the values it picked (name, wealth, race).

a mysterious tome, a polished shield
The Gnoll Wizards' Lair
The gnoll wizards has taken refuge in a hidden lair deep in the pond. It is up to the adventurers to find the lair and put an end to the gnoll wizards' reign of terror.

Dellynine