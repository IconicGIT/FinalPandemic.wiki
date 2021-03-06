* Narrative structure: Description of the background storyline for the game
* Analysis of each level: difficulty, items / power-ups / enemies / bosses. Collision layout.
* Gameplay: Describe the mechanics of how the player actually plays the game. What rules
does the game implement? What objects need to be defined, what events need to be raised, and what actions are fired for each event? It may be useful to break the objects down into subcategories - player character, 'non-player characters' (e.g. 'monsters'), room objects (walls, doors), scoring/health objects (treasure, fuel pellets, first aid kits etc.), controller objects etc.
* Controls: Describe the user controls and how these relate to user actions (keyboard/mouse/gamepad)

# Contents
1. [Narrative Structure](https://github.com/IconicGIT/FinalPandemic/wiki/design#narrative-structure)

2. [Analysis of each level](https://github.com/IconicGIT/FinalPandemic/wiki/design#analysis-of-each-level)

3. [Gameplay](https://github.com/IconicGIT/FinalPandemic/wiki/design#gameplay)

4. [Controls](https://github.com/IconicGIT/FinalPandemic/wiki/design#controls)

# Narrative Structure
The players are members of Wolf Force, a team of secret mercenaries. They play as Joseph Gipson (player 1), Howard Powel (player 2) and Thomas Clarke (player 3). The objective of the team is to rescue an ex-president that has been kidnapped by rebels in Zutula, a dictatorial country in africa. The game has 7 levels in the original version. The last being a final boss where you fight against the HerculesPlein to finally save the ex-president.

# Analysis of each level

## Difficulty
The difficulty of Mercs does not increment significantly as you keep playing. The elements that make the difficulty are the number of enemies, the bullets and the size of your life bar, which can increase using power ups. Despite that, the difficulty is considered high for those who try the game for the first time, mostly because the game demands the player to know abot precise positioning and effective usage of the weapons.

## Items
Through the game the player will be able to collect differents items that will influenciate the way of playing. Weapons, bandages, power-ups and extra point elements are avaible. These items will be secretly hidden, commonly in wooden boxes scattered across the  map.

<img src="https://github.com/IconicGIT/FinalPandemic/blob/main/Wiki%20Images/mercs_design_items.jpg" width=1200 align=middle>
<p>&nbsp;</p>

- When you pick up a weapon, you will automatically change to that weapon without being able to change by any other means than picking up another one of the same type.

- There is a maximum of **one** item each type in each map, exeptuating the Megacrush item.

## Enemies

### Mission 1

|Enemy   |   Name   | Type | Description |
|:--------:|:--------:|:----:|:----------
| ![Soldier][enemy_1]| Soldier|Common | They are the most common enemies the player will fight against. They will shoot a bunch of bullets in the player's direction. They also have the ability to trow bombs.|
|![Boss][boss_1]| Harrier Jet | **Boss** | The Boss of the 1st mission. It will shot at player following a similar pattern to the movement of the player.|

[enemy_1]:http://www.arcadequartermaster.com/capcom/mercs/enemy_soldier1.png "Soldier 1"
[boss_1]:http://www.arcadequartermaster.com/capcom/mercs/boss1.png "Boss 1"


### Mission 2

|Enemy   |   Name   | Type | Description |
|:--------:|:--------:|:----:|:----------
| ![Soldier][enemy_1]| Soldier| Common | They are the most common enemies the player will fight against. They will shoot a bunch of bullets in the player's direction. They also have the ability to trow bombs.|
|![Army Jeep][army_jeep]| Army Jeep| Vehicle| They carry a Soldier that will shot a bunch of bullets in the player's direction. It has more resistance against the bullets than the common soldiers. Once unoccupied, the player may ride on them.|
|![Boss][boss_1]| Harrier Jet | **Boss** | The Boss of the 1st mission. It will shot at player following a similar pattern to the movement of the player.|

[army_jeep]: http://www.arcadequartermaster.com/capcom/mercs/enemy_jeep.png "Army Jeep"
[boss_1]: http://www.arcadequartermaster.com/capcom/mercs/boss1.png "Boss 1"


### Mission 3
### Mission 4
### Mission 5
### Mission 6

# Gameplay
# Controls
The controls of the arcade version of Mercs are very simple. The game allowed multiplayer up to three people using the same machine. Each player had a set of controls composed by 1 joystick with 8 directions for moving the character, 1 button to shot and 1 button to use the *Megacrush*.

<img src="https://images.launchbox-app.com/5dd18d61-3a8f-4dbc-9d65-7ffdcbb9c8f0.png" width=1600 align=middle>
<p>&nbsp;</p>

*Mercs Arcade Controls.*
