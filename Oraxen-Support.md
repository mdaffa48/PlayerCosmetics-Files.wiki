We have brought Oraxen support into Player Cosmetics, now you can use Oraxen items on Player Cosmetics. Let's see some examples of how to use Oraxen id to create an item!
> The syntax to use Oraxen item is oraxen;(id)

## Examples
Let's say you have an Oraxen item with ID `pot_with_gold` and you want to use that model for one of your cosmetics. You can do that by simply putting `oraxen;pot_with_gold` on the material value, automatically **Player Cosmetics** will convert that material value into an Oraxen item and you don't need to enter custom model data value anymore.
> You can also use this feature on any items that are from Player Cosmetics, which means you can use Oraxen item on the cosmetic GUI configuration.
```yaml
cosmetic-item:
  material: "oraxen;pot_with_gold"
  display-name: "&#fafb2e&Pot With Gold"
  glowing: false
  lore:
    - "&7Any information here..."
    - "&7Axolotl is great!"
    
type: BACKPACK
permission: "cosmetics.backpack.pot_with_gold"
paintable: false

unlockedItem:
  material: "oraxen;pot_with_gold"
  name: "&#fafb2e&Pot With Gold"
  glowing: false
  lore:
    - ""
    - "&7https://store.example.com"
    - " &3➜ Click to toggle"
    
lockedItem:
  material: "oraxen;pot_with_gold"
  name: "&cPot With Gold"
  glowing: false
  lore:
    - "&cYou do not currently own this"
    - "&ccosmetic, but you can buy it"
    - "&cfrom out store."
    - ""
    - "&7https://store.example.com"
    - " &3➜ Click to toggle preview"
```
