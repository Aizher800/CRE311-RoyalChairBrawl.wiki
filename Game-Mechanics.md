Game Mechanics is a subpage of the [Game Design](https://github.com/Aizher800/CRE311-RoyalChairBrawl/wiki/Game-Design) page.

## Game Conditions
### Win
There are two. The first being, whoever sits in a chair the longest overall wins. The second being whoever survives until the end of the match. On winning, the camera will zoom in/focus on the player with the highest score. Their character will do a victory emote and a menu will appear with the buttons 'Return to Main Menu' and 'Play Again'.

### Loss
The player has 100 hp and two lives. Once they lose all hp, they die and wait until respawned. They also lose a life. Once all lives are gone, they lose and must wait until the end of the match.

## Player Movement & Controls
### Keyboard
**A  -** Left

**D  -** Right

**Space Bar / W  -**  Jump

**Q  -** Light Attack

**E  -** Heavy Attack
 
**R  -** Super Ability
### Controller
**Left Toggle** - Movement

**X** - Light Attack

**Y** - Heavy Attack

**A** - Jump 

**LT & RT** - Super Ability


## Player Behaviour
Each character has a unique light attack, heavy attack and super ability. Light is -2hp, heavy is -5hp and super. Super's damage depends on the character's ability as it could vary. 

Super abilities will fill up slowly every real-time second before the player can use it. 

E.g. The game starts. Players must wait x seconds until the Super Ability can be used. Once available, the player may activate it anytime. Once activated, the player must wait for x seconds to use it again.

## UI Behaviour
Each character will have a health bar shown at the bottom of the screen, helping players indicate the health points which the character has in real-time. The number of lives shown would also be near the health bar. Either a name or an avatar picture of the character will also be shown, to indicate who's health bar it belongs to clearly.

## In-Game Interactable Items

### Chair
By sitting on a chair, players increase their score. It does not despawn in the level. Aside from being a point grab, it can also be used as a melee or projectile weapon against other players. On impact with another player, it deals damage before settling where it lands. If a player is hit, while equipped with the chair, they drop it.

Once it falls on the ground, a **cooldown** of 2 seconds begins. During that cooldown, the chair can not be picked up for use as a weapon. It can however, still be sat on for points. After the cooldown is over, it can be used as a weapon again.

While the chair is equipped, the character unequips their default weapon and vice versa when losing the chair.

### Power-Ups 
There are a couple of simple power-ups that will be available:
   - Speed Boost
   - Strength Boost
   - Resistance Boost 


## Character Attacks and Abilities

### Plague Doctor

**Light Attack -** Fast strike fencing style

**Heavy Attack -** Overhead strike like a hammer

**Super Ability -** Plague Cloud. Summons an AoE (Area of Effect) cloud around the Plague Doctor. Anyone who touches it will be damaged -2HP overtime for 5 seconds. Cloud Disappears when a character is affected.



### Monkey King

**Light Attack -** Fast stabbing strike

**Heavy Attack -** Sweeping strike

**Super Ability -** Magic Clone. Summons a clone of Monkey King that charges in the direction Monkey King is facing dealing chain damage. Anyone who makes contact with the clone will receive -3 to -4 HP after which the clone disappears. The clone will also disappear if it runs off the arena.  

***
**Contributors:** Aisha, Erin, Hamish & Brock(by technicality)

**Reviewed by:** Matt - 08/05/2020
