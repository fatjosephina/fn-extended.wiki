## Background
![image](https://github.com/fatjosephina/fn-extended/assets/55261891/802aef6d-b518-484f-9aa2-11f941032fac)

* To understand what sort of designs are possible and create a design guide for myself, I first studied the metrics present in Fortnite with a metrics gym.
* I used powers of 2, which are not normally standard in game creation but which are the default settings for Fortnite.
## Metrics
### Jump Height
*  I am using intervals of 64 which is roughly half the height of a player.
* **Regular Jump Height:** With a regular jump, players can reach a platform 192 units high. A platform 256 units high and above cannot be reached. I will ensure all platforms that cannot be jumped on with a regular jump are at least 320 units high for player clarity.
* **Regular Jump + Mantle Height:** With a regular jump and a mantle, players can reach a platform 512 units high. A platform 576 units high and above cannot be reached. However, I will ensure to not use any platform heights between 448 and 576 for regular jump + mantle interactions for player clarity.
* **Sprinting Jump Height:** With a running jump, players can reach a platform 256 units high. A platform 320 units high and above cannot be reached. I will ensure all platforms that cannot be jumped on with a running jump are at least 384 units high for player clarity.
* **Sprinting Jump + Mantle Height:** With a running jump + mantle, players can reach a platform 576 units high. A platform 640 units high and above cannot be reached. However, I will ensure not to use any platform heights between 512 and 640 units high for player clarity.
### Jump Distance
* I am using intervals of 256 which is half the length of a grid square.
* **Regular Jump Distance:** With a regular jump, players can easily reach a platform 256 units away and nearly reach a platform 512 units away. For player clarity, I will not use any platforms with a distance in between 256 and 512 units.
* **Regular Jump + Mantle Distance:** With a regular jump and a mantle, players can reach a platform 512 units away. 512 units will be the standard jump distance for jump + mantle interactions.
* **Sprinting Jump Distance:** With a running jump, players can reach a platform 512 units away. 512  units will be the standard jump distance for running jump interactions.
* **Sprinting Jump + Mantle Distance:** With a running jump + mantle, players can reach a platform 768 units away. Distances between 640 and 768 units will be the standard jump distance for running jump + mantle interactions.
### Step Height
* 24 units. Fortnite standard.
### Door Height
* 224 units minimum. Fortnite standard.
### Hallway Widths
* **Standard Hallway:** 516 units. Fortnite standard for wall pieces.
* **Large Hallway:** 1032 units. Twice as large as the standard hallway.
## Differences from Base Fortnite
* Since I want a faster-paced action game, the player sprint will recharge immediately when the player stops sprinting. The sprint recharge is also faster than the default speed.