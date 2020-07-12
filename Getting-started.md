# Animations
Currently you are limited to the 2 premade animations, Shake and Pouch animation see preview below, the animations looks more smooth ingame depending on your server's tps.

Shake Animation\
![Shake Animation](https://media.giphy.com/media/jRelPoA6V2hM8dvqFn/giphy.gif)\
Pouch Animation\
![Pouch Animation](https://media.giphy.com/media/eiXhRl9eM02lytbpUr/giphy.gif)

_Note: I will be adding more animations to the plugin aswell as a way of adding your own custom animations. The latest version of the plugin dont have any form of customization for animations, but this will be added in a later version._

***

# Reward Actions
Reward actions is actions that happens when player gets a reward from a crate. There is a set of actions that can be used to make your experience with MaskedCrates much easier and more convenient.
 
### [item]
Do you want to give the user an item? the [item] action requires a material and an amount which is done like: "_[item] DIAMOND_SWORD,1_". The first value after the action should be the material which should be the spigot material [HERE](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html). Seperated with a "," the amount of items is specified, this has too be a whole number.

(optional) you can specify a custom displayname for the item by adding ",displayname:<name>" which should also be seperate with a "," (you can use colorcodes, but rgb for 1.16 users is not yet supported). The action should look like this: "_[item] DIAMOND_SWORD,1,displayname:&cGod Sword_"

(optional) you can also add enchantments to the item by adding ",enchants[<vanilla_enchantment>:level]". The enchantment has too be the vanilla enchant see list [HERE](https://www.digminecraft.com/lists/enchantment_list_pc.php). To specify multiple enchantment just add more using ";" to seperate them. The item should look like this now: "_[item] DIAMOND_SWORD,1,displayname:&cGod Sword,enchants[sharpness:6;unbreaking:3]_"

### [money]
### [console]
### [player]
### [xp]
### [crate]

***

# Frequently asked questions
coming soon lol
