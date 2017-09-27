# Abstract


This project by Luke Hoffman is a video game created in Unity. The game is a Tower Offense game, where the player sends hordes of enemies to attack an objective guarded by AI Controlled Turrets.

## September 26, 2017

As cliché as this will sound, especially after forewarnings, there was research being done on the game for the first week of the year, mainly looking at the Tower Defense minigames found in Warcraft 3, the video game Defense Grid, and the video game Anomaly: Warzone Earth for some inspiration as to how I want to tackle a Tower Offense game. This lead to some procrastination and the inevitable "I'm biting off more than I can chew" for my project, as I tried to go big and instead had a mess of work.

So as the deadline for Benchmark 1 came up, I bit the bullet and started fresh with a program and some tutorials from Unity. So here's a list of what has been achieved.

* Created a Turret which can track an Object, though it's very slow and unrefined
* Created scripts for Bullets, both an Abstract and one simple Bullet. They work, and have the basics, but rely too much on using the Unity interface, rather than scripts, so that will need to change
* Created scripts for Minions, both an Abstract and one simple Unit named "TheHero." The only thing this script does is keep track of the Minions health, remove the bullets when they collide with the Minion, and remove TheHero when his health is 0 or less.
* Set up code for future things, such as movement of minions or more complex projectiles/bullets.

As it stands, it's too rough for my liking, but I am impressed with how well everything works. As much as I'd like to refine the workings I have right now, I actually think I will move onto some sort of UI next... I'm unsure yet, though. Something simple, like "point and click to drop a minion", and then have the minions run to a goal. Something playable, in other words. After I get something working with that, I may look into refining some of the other things. I have an idea for another turret that I will jot down here for future use: Rocket Turret, which has a hidden/invisible "block" hanging over the turret, and located between the turret and target. The idea is that the "firing" of the turret will actually fire at the invisible block, before curving and aiming toward a minion/target, to give the illusion that it has some sort of parabolic arc. But that's simply something I want, and is definitely not a necessity.
