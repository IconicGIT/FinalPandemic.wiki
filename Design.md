# Contents
1. [Narrative Structure](https://github.com/IconicGIT/FinalPandemic/wiki/design#narrative-structure)

2. [Analysis of each level](https://github.com/IconicGIT/FinalPandemic/wiki/design#analysis-of-each-level)

3. [Gameplay](https://github.com/IconicGIT/FinalPandemic/wiki/design#gameplay)

4. [Controls](https://github.com/IconicGIT/FinalPandemic/wiki/design#controls)

<p>&nbsp;</p>

# Narrative Structure
The players are members of Wolf Force, a team of secret mercenaries. They play as Joseph Gipson (player 1), Howard Powel (player 2) and Thomas Clarke (player 3). The objective of the team is to rescue an ex-president that has been kidnapped by rebels in Zutula, a dictatorial country in africa. The game has 7 levels in the original version. The last being a final boss where you fight against the HerculesPlein to finally save the ex-president.

<p>&nbsp;</p>

# Analysis of each level

## Difficulty
The difficulty of Mercs does not increment significantly as you keep playing. The elements that make the difficulty are the number of enemies, the bullets and the size of your life bar, which can increase using power ups. Despite that, the difficulty is considered high for those who try the game for the first time, mostly because the game demands the player to know abot precise positioning and effective usage of the weapons.

## Items
Through the game the player will be able to collect differents items that will influenciate the way of playing. Weapons, bandages, power-ups and extra point elements are avaible. These items will be secretly hidden, commonly in wooden boxes scattered across the  map.

|Item  |   Name   | Type | Description |
|:--------:|:--------:|:----:|:----------
| ![Power-Up][power_up]| Power-Up| Consumable | Increases the range of the weapon until a maximum of 10 levels.|
| ![Megacrush][megacrush]| Megacrush| Weapon | On used, it blasts a huge amount of damatge in all enemies currently in the screen. The amount of them in the game is limited.|
| ![Assault Rifle][assault_rifle]| Assault Rifle| Weapon | The first weapon the player carries upon starting the game. A well-balanced weapon used for firing bullets rapidly.|
| ![Shotgun][shotgun]| Shotgun | Weapon | The bullets are distributed in a wide area. The nearer the enemy is, the more bullets it will end up with.|
| ![Flamethrower][flamethrower]| Flamethrower| Weapon | Hold the button to project a fire stream. Useful against crowds of enemies.|
| ![Greande Launcher][grenade_launcher]| Greande Launcher| Weapon | With massive attack power, throws a grenade that damages the enemy in a wide area upon its landing.|
| ![Vitality Gauge Up][vitality_up]| Vitality Gauge Up | Consumable | When adquiring it, it raises the player life by expanding their life bar by 8 points each pickup.|
| ![Hamburguer][hamburguer]| Hamburguer| Score | Has a value of 500 points.|
| ![Medal][medal]| Medal | Score  | Has a value of 1000 points.|
| ![Spinach][spinach]| Spinach | Score | Has a value of 2000 points.|
| ![Chicken][chicken]| Chicken| Score  | Has a value of 3000 points.|
| ![Barbecue][Barbecue]| Barbecue | Score  | Has a value of 5000 points.|
| ![Medicine][medicine]| Medicine | Vitality restorer | Upon consuming, restores the full life of the player.|
| ![Crate][crate]| Crate| Destroyable Object| The items will be contained in these objects across the map.|

> All the *score* items will recover partially the life bar of the player.

[power_up]: http://www.arcadequartermaster.com/capcom/mercs/item_pow.png "Power-Up"
[megacrush]: http://www.arcadequartermaster.com/capcom/mercs/item_mega.png "Megacrush"
[assault_rifle]: http://www.arcadequartermaster.com/capcom/mercs/gun_rifle.png "Assault Rifle"
[shotgun]: http://www.arcadequartermaster.com/capcom/mercs/gun_shot.png "Shotgun"
[flamethrower]: http://www.arcadequartermaster.com/capcom/mercs/gun_flame.png "Flamethrower"
[grenade_launcher]: http://www.arcadequartermaster.com/capcom/mercs/gun_grenade.png "Greande Launcher"
[vitality_up]: http://www.arcadequartermaster.com/capcom/mercs/item_vital.png "Vitality Gauge Up"
[hamburguer]: http://www.arcadequartermaster.com/capcom/mercs/item_burger.png "Hamburguer"
[medal]: http://www.arcadequartermaster.com/capcom/mercs/item_medal.png "Medal"
[spinach]: http://www.arcadequartermaster.com/capcom/mercs/item_spinach.png "Spinach"
[chicken]: http://www.arcadequartermaster.com/capcom/mercs/item_chicken.png "Chicken"
[barbecue]: http://www.arcadequartermaster.com/capcom/mercs/item_meat.png "Barbecue"
[medicine]: http://www.arcadequartermaster.com/capcom/mercs/item_medkit.png "Medicine"
[crate]: http://www.arcadequartermaster.com/capcom/mercs/item_crate.png "Crate"

- When you pick up a weapon, you will automatically change to that weapon without being able to change by any other means than picking up another one of the same type.

- There is a maximum of **one** item each type in each map, exeptuating the Megacrush item.

## Enemies

### Mission 1

|Enemy   |   Name   | Type | Description |
|:--------:|:--------:|:----:|:----------
| ![Soldier][soldier_1]| Soldier|Common | They are the most common enemies the player will fight against. They will shoot a bunch of bullets in the player's direction. They also have the ability to trow bombs.|
|![Boss][boss_1]| Harrier Jet | **Boss** | The Boss of the 1st mission. It will shot at player following a similar pattern to the movement of the player.|

[soldier_1]:http://www.arcadequartermaster.com/capcom/mercs/enemy_soldier1.png "Soldier 1"
[boss_1]:http://www.arcadequartermaster.com/capcom/mercs/boss1.png "Harrier Jet"


### Mission 2

|Enemy   |   Name   | Type | Description |
|:--------:|:--------:|:----:|:----------
| ![Soldier][soldier_1]|   Soldier  | Soldier | They are the most common enemies the player will fight against. They will shoot a bunch of bullets in the player's direction. They also have the ability to trow bombs.|
|![Army Jeep][army_jeep]| Army Jeep| Personnel Carrier| They carry a Soldier that will shot a bunch of bullets in the player's direction. It has more resistance against the bullets than the common soldiers. Once unoccupied, the player may ride on them.|
|![Guard Tower][guard_tower]| Guard Tower | High Power Defense | Two soldiers will stand at the top of the structure. It will resist a great amount of damage. The soldiers shoot independently. If the player stands in the soldier's range (from the front to 90º to the left and from front to 90º to the right) the single soldier will shoot. If the player remains in front of the struture, both soldiers will shot. Destroyable structure.|
|![Battle Tank][battle_tank_green]| Battle Tank | Siege Vehicle | Carrying a Soldier at the top, it will shoot bullets in the player's direction consinuously and rockets from time to time. No rideable in this mission.|
|![Bike Rider][bike_rider]| Bike Rider| Mounted Defense |The Soldier will thow bombs to the player's position. They will run away when the player approaches. The bike is not rideable.|
|![Siege Tank][boss_2]| Siege Tank| **Boss** | It will thow flares of many sizes through its multiple flamethrowers situated at the top and in both of its sides. It also has the ability to launch two missiles from its rear at once. It will also throw small bullets to prevent the player from staying in place.|

[army_jeep]: http://www.arcadequartermaster.com/capcom/mercs/enemy_jeep.png "Army Jeep"
[guard_tower]: http://www.arcadequartermaster.com/capcom/mercs/enemy_tower.png "Guard Tower"
[battle_tank_green]: http://www.arcadequartermaster.com/capcom/mercs/enemy_tank1.png "Green Battle Tank"
[bike_rider]: http://www.arcadequartermaster.com/capcom/mercs/enemy_bike.png
[boss_2]: http://www.arcadequartermaster.com/capcom/mercs/boss2.png "Siege Tank"


### Mission 3

|Enemy   |   Name   | Type | Description |
|:--------:|:--------:|:----:|:----------
| ![Soldier][soldier_2]| Soldier | Soldier | They are the most common enemies the player will fight against. They will shoot a bunch of bullets in the player's direction. They also have the ability to trow bombs.|
| ![Cannoneer][cannoneer]| Cannoneer | Soldier | They will shoot missiles at the player's position.|
| ![Armored Personnel Carrier][armored_personnel_carrier_support]|  Armored Personnel Carrier (Support)| Personnel Carrier| This carrier will bring more Soldiers to the battle whilst firing bullets to the player's position at the same time with the two Soldiers it carries at the top.|
| ![Armored Personnel Carrier][armored_personnel_carrier_attack_green]|  Armored Personnel Carrier (Attack)| Personnel Carrier| This carrier will launch a missile from time to time and also will shoot at the player's position with the two Soldiers it carries at the top.|
| ![Turret][turret]| Turret | Static Defense| The Turret will remain immobile whilst launching missiles at the player's position. Destroyable Structure.|
| ![Gunner][gunner]| Gunner | Mounted Defense| The Gunner will remain immobile whilst firing lines of bullets at the player's position. The player may ride the machine at some point during the mission.|
| ![Artillery][artillery]| Artillery| Static Defense| The  Artillery will fire two lines of bullets at the player's position every short amount of time. Destroyable structure.|
| ![Scorpion][scorpion]| Scorpion | **Boss**| The Scorpion will shoot bullets using its machine gun whilst also launching lines of missiles in the player's direction. It moves from up to down and from left to right. It will land to bring Soldiers to the battle and fly away to return moments after and attack again.|

[soldier_2]: http://www.arcadequartermaster.com/capcom/mercs/enemy_soldier2.png "Soldier 2"
[cannoneer]: http://www.arcadequartermaster.com/capcom/mercs/enemy_bazooka.png "Cannoneer"
[armored_personnel_carrier_support]: http://www.arcadequartermaster.com/capcom/mercs/enemy_apc1.png "Suppoerter Armored Personnel Carrier "
[armored_personnel_carrier_attack_green]: http://www.arcadequartermaster.com/capcom/mercs/enemy_apc2.png "Green Missile Launcher Armored Personnel Carrier"
[turret]: http://www.arcadequartermaster.com/capcom/mercs/enemy_turret.png "Turret"
[gunner]: http://www.arcadequartermaster.com/capcom/mercs/enemy_cannon.png "Gunner"
[artillery]: http://www.arcadequartermaster.com/capcom/mercs/enemy_artillery.png "Artillery"
[scorpion]: http://www.arcadequartermaster.com/capcom/mercs/boss3.png "Scorpion"


### Mission 4

|Enemy   |   Name   | Type | Description |
|:--------:|:--------:|:----:|:----------
| ![Soldier][soldier_1]|   Soldier  | Soldier | They are the most common enemies the player will fight against. They will shoot a bunch of bullets in the player's direction. They also have the ability to trow bombs.|
| ![Cannoneer][cannoneer]| Cannoneer | Soldier | They will shoot missiles at the player's position.|
| ![Marine][marine]| Marine | Soldier | They will ambush the player underwaterwater, only to exit next to the player's position ready to attack in short distance.|
| ![Boat Rider][boat_rider]| Boat Rider | Mounted Defense| They move fast in the water and are slightly more resistant than the Soldiers and Marines. They also have the ability to shoot two torpedoes at the player's direction. The player may be able to ride the boat at some point in the mission.|
| ![Battleship][battleship]| Battleship | **Boss**| It will shoot bursts of bombs that will land somewhere near the player's position. Once its cannons are broken, the huge flamethower on its top will throw great flares of fire in the player's diretion.|


[marine]: http://www.arcadequartermaster.com/capcom/mercs/enemy_marine.png "Marine"
[boat_rider]: http://www.arcadequartermaster.com/capcom/mercs/enemy_boat.png "Boat Rider"
[battleship]: http://www.arcadequartermaster.com/capcom/mercs/boss4.png "Battleship"


### Mission 5

|Enemy   |   Name   | Type | Description |
|:--------:|:--------:|:----:|:----------
| ![Soldier][soldier_3]| Soldier | Soldier | They are the most common enemies the player will fight against. They will shoot a bunch of bullets in the player's direction. They also have the ability to trow bombs.|
|![Battle Tank][battle_tank_blue]| Battle Tank | Siege Vehicle | Carrying a Soldier at the top, it will shoot bullets in the player's direction consinuously and rockets from time to time. The player may ride the machine at some point of the mission.|
|![Truck][truck]| Truck | Personnel Carrier | It will bring Soldiers to the battle. No rideable.|
| ![Armored Personnel Carrier][armored_personnel_carrier_attack_blue]|  Armored Personnel Carrier (Attack)| Personnel Carrier| This carrier will launch a missile from time to time and also will shoot at the player's position with the two Soldiers it carries at the top.|
| ![Landmine][landmine]| Landmine | Static Defense | The Landmine will explode if entering in contact with the player.|
|![Army Jeep][army_jeep]| Army Jeep| Personnel Carrier| They carry a Soldier that will shot a bunch of bullets in the player's direction. It has more resistance against the bullets than the common soldiers. Once unoccupied, the player may ride on them.|
|![Enemy Supply Line][enemy_supply_line]| Enemy Supply Line| **Boss**| A huge machine which weaponry consists of three large missile launchers, small guns that will prevent the player from remaining still, small blue fire firethrowers and a section dedicated to launch seeker missiles at the end.|

[soldier_3]: http://www.arcadequartermaster.com/capcom/mercs/enemy_soldier3.png "Soldier 3"
[battle_tank_blue]: http://www.arcadequartermaster.com/capcom/mercs/enemy_tank2.png "Blue Battle Tank"
[truck]: http://www.arcadequartermaster.com/capcom/mercs/enemy_truck.png "Truck"
[armored_personnel_carrier_attack_blue]: http://www.arcadequartermaster.com/capcom/mercs/enemy_apc3.png "Blue Missile Launcher Armored Personnel Carrier"
[landmine]: http://www.arcadequartermaster.com/capcom/mercs/enemy_mine.png "Landmine"
[enemy_supply_line]: http://www.arcadequartermaster.com/capcom/mercs/boss5.png "Enemy Supply Line"


### Mission 6

|Enemy   |   Name   | Type | Description |
|:--------:|:--------:|:----:|:----------
| ![Soldier][soldier_4]| Soldier |Common | They are the most common enemies the player will fight against. They will shoot a bunch of bullets in the player's direction. They also have the ability to trow bombs.|
|![Battle Tank][battle_tank_blue]| Battle Tank | Siege Vehicle | Carrying a Soldier at the top, it will shoot bullets in the player's direction consinuously and rockets from time to time. No rideable in this mission.|
|![Forklift][forklift]| Forklift | Siege Vehicle | Drived by Soldiers, they will try to roll over the player.|
| ![Armored Personnel Carrier][armored_personnel_carrier_attack_blue]|  Armored Personnel Carrier (Attack)| Personnel Carrier| This carrier will launch a missile from time to time and also will shoot at the player's position with the two Soldiers it carries at the top.|
|![Fighter Plane][fighter_plane]| Fighter Plane| Higher Power Defense | Drived by a Soldier, they will attermpt to hurt the player using their machine guns, which only points to their front.|
| ![Turret][turret]| Turret | Static Defense| The Turret will remain immobile whilst launching missiles at the player's position. Destroyable Structure.|
| ![Missile Launcher][missile_launcher]| Missile Launcher| **Boss**| It has a huge amout of life. It will launch bursts of missiles that will land near the player's last position with shorts break in between, causing a lot of damage.|

[soldier_4]: http://www.arcadequartermaster.com/capcom/mercs/enemy_soldier4.png "Soldier 4"
[forklift]: http://www.arcadequartermaster.com/capcom/mercs/enemy_forklift.png "Forklift"
[fighter_plane]: http://www.arcadequartermaster.com/capcom/mercs/enemy_jet.png "Fighter Plane"
[missile_launcher]: http://www.arcadequartermaster.com/capcom/mercs/boss6.png "Missile Launcher"

### The Final Mission: Rescue

In the last mission, the player will have to prevent a plane from taking flight, damaging the plane whilst evading bursts of missiles coming from the plane's missile launchers.

![Final Mission: Rescue](http://www.arcadequartermaster.com/capcom/mercs/mission7.png "Final Mission: Rescue")


> **Note**: In mission 6 the Battle Tank and Armored Personnel Carrier sprites are in color grey, but we could not find images of them. However, this does not affect any other aspect other than the color.

<p>&nbsp;</p>

# Gameplay

### General
The way of playing Mercs is not very complicated. The game puts the player in the middle of the field and some time later enemies start to appear. The player must think strategically to positionate themselves in such a way that they can evade the bullets and at the same time align with the enemies to fire their weapon and neutralize them.

Each mission is expected to be completed (boss included, except in mission 5) within a period of time ( usually between 200 and 300 seconds). If not, the current game ends with the player losing.

The main objective is to finish the missions, and in the end, rescue the ex-president, but because it is an arcade, the objective in its whole is to accumulate the highest score among all the previous players.

### Player movement
The  way the player behaves is completely given by the controls the game has. The player can only move in 8 direcions (up, down, right and left with its combinations), and can shoot using the left button.

One curiosity about the player movement is that it usually remains between slightly lower than half of the screen height (from the bottom) and the true bottom of the screen. The camera moves foward (up of the screen) when the player also does so, but the peculiarity is that it cannot move down, so if the player forgets to get an item and moves foward, it cannot return to pick it up again. The horizontal movement is free at the player's will.

### Enemies

The way the game introdues the enemy is by making them appear outside the screen and then making them walk in the player's direction. Soldiers will never stop coming, and is the player's responsability to move fowards evading and neutralizing the enemies they need to. At some point, vehicles such tanks or armored carriers will enter the screen, those will not appear again unless the player keeps going foward in the mission.

The encounters against the bosses are usualy alone with the player. No soldiers will enter the screen more than those that were in that place when the boss appeared. Depending on the boss, it may bring allies to the battle, usually Soldiers. Once the boss is defeated, the mission will be completed automatically.

### Items

The items will usually appear after destroying crates that are distributed across each map. The items, while staying in the floor, will flash every short period of time to make the player aware of them. Once adquired, most of the items will take effect instantly (healing the player, changing their weapon or adquiring points), exceptuating the Megacrush, that will only add the amount the player had previously, only to be used when the player decides to do so.

#### Weapons

At the beginning of each mission, the player will appear with the assault rifle, and will only change their weapon finding other weapons in the battlefield.

### Score

As every arcade does, the objective in its whole is to get the maximum score in the game. To achieve this goal, the player will accumulate score as they play defeating enemies and collecting *score* items (medals, food, etc.), and at the end of each mission, the game will add more score depending on how the player ended the mission. It will add points for finishing early, having the life bar full, and the number of Megacrushes they have left at that moment.

The score wil show always at the top left of the screen, near the player's character face. 

### Game Over

The game only finishes in two ways: the player completes the game, or it empites its life bar. In case the player dies, it will have the possibility to revive again and keep playing inserting another coin.

<p>&nbsp;</p>

# Controls
The controls of the arcade version of Mercs are very simple. The game allowed multiplayer up to three people using the same machine. Each player had a set of controls composed by 1 joystick with 8 directions for moving the character, 1 button to shot and 1 button to use the *Megacrush*.

<img src="https://www.gamesdatabase.org/Media/SYSTEM/Arcade/CP/big/Mercs_-_1990_-_Capcom.jpg" width=720 align=middle>

<p>&nbsp;</p>

*Mercs Arcade Controls.*
