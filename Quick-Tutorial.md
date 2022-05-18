# How to use hex color
We use a library called [MineDown](https://github.com/Phoenix616/MineDown), which was created by amazing developer [Phoenix616](https://github.com/Phoenix616), with his library we're able to use hex color and normal color codes on Player Cosmetics, not just normal hex, but you can also use gradient color and rainbow color, see below for examples!
To use hex color, you just simply use it like using normal Minecraft color codes, here's the syntax:

<img src="https://i.imgur.com/RxPyuNO.png">

# How to add default color to cosmetic
Now you can add default color to each item on Player Cosmetics, but of course, the requirement is that the material of the item must be the material that can be colored.

To add default color, simply just add these options to your cosmetics file.
```yaml
default-color:
  red: (int value)
  green: (int value)
  blue: (int value)
```

And here's the example of the full config:
```yaml
# The cosmetic item that is gonna be used on
# the backpack model
cosmetic-item:
  material: LEATHER_HORSE_ARMOR
  display-name: "&rainbow&Colorable Bag"
  customModelData: 10034
  glowing: false
  lore:
    - "&7This is the colorable bag"
    - "&7you can put any color on this bag"

default-color:
  red: 0
  green: 255
  blue: 0

# Commands that will be executed after equipping cosmetics
# Use {player} for the player's username
commands-on-equip: []

# Commands that will be executed after unequipping cosmetics
# use {player} for the player's username
commands-on-unequip: []

# The type of the cosmetics
# Currently available cosmetics:
# - BACKPACK
# - HELMET
type: BACKPACK

# The permission to use the cosmetic
permission: "cosmetics.backpack.bag"

# Can this item's color change? When it's set to 'true'
# upon equipping it on cosmetics GUI, it will open-color selection GUI instead
# however, there are certain requirements for the paintable cosmetic.
# Requirements:
# - The material for the cosmetic must be a color-changeable material, such as
#   leather armor, leather horse armor, etc.
# - This paintable option must be set to true
paintable: true

# This information will be used on cosmetic gui when player
# have permission to use this cosmetic.
unlockedItem:
  material: LEATHER_HORSE_ARMOR
  customModelData: 10034
  name: "&bBag &a(Unlocked)"
  glowing: false
  lore:
    - ""
    - "&7https://store.example.com"
    - " &3➜ Click to toggle"

# This information will be used on cosmetic GUI when the player doesn't
# have permission to use this cosmetic.
lockedItem:
  material: PAPER
  customModelData: 8011
  name: "&bBag &c(Locked)"
  glowing: false
  lore:
    - "&cYou do not currently own this"
    - "&ccosmetic, but you can buy it"
    - "&cfrom out store."
    - ""
    - "&7https://store.example.com"
    - " &3➜ Click to toggle preview"
```

# How to add color in default GUI item
To set a default color on normal items is slightly different than setting a default color on cosmetics.
In this example, we will try to create a unequip button with the default color.
```yaml
backButton:
  type: UNEQUIP_BACKPACK
  material: LEATHER_BOOTS
  color:
    red: 255
    green: 0
    blue: 0
  customModelData: 8000
  name: '&cUnequip Backpack'
  glow: false
  slots: [43]
  lore: []
```