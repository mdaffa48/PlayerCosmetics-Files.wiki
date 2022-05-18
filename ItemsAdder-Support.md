Other than Oraxen support, we also bring ItemsAdder support for Player Cosmetics. The usage of this feature is the same as Oraxen but all you need to do is change the prefix of the syntax, see the hint below!
> The syntax to use ItemsAdder item is ia;(id)

<h3>Examples</h3>
Let's say you have an ItemsAdder item with ID `angel_wing` and you want to use that model for one of your cosmetics. You can do that by simply putting `ia;angel_wing` on the material value, automatically Player Cosmetics will convert that material value into an ItemsAdder item and you don't need to enter custom model data value anymore.
> You can also use this feature on any items that is from Player Cosmetics, which means you can use ItemsAdder item on the cosmetic GUI configuration.

```yaml
cosmetic-item:
  material: "ia;angel_wing"
  display-name: "&d&lAngel Wing"
  glowing: false
  lore:
    - "&7Any information here..."
    - "&7Axolotl is great!"
    
type: BACKPACK
permission: "cosmetics.backpack.angel_wing"
paintable: false

unlockedItem:
  material: "ia;angel_wing"
  name: "&d&lAngel Wing &a(Unlocked)"
  glowing: false
  lore:
    - ""
    - "&7https://store.example.com"
    - " &3➜ Click to toggle"
    
lockedItem:
  material: "ia;angel_wing"
  name: "&d&lAngel Wing &c(Locked)"
  glowing: false
  lore:
    - "&cYou do not currently own this"
    - "&ccosmetic, but you can buy it"
    - "&cfrom out store."
    - ""
    - "&7https://store.example.com"
    - " &3➜ Click to toggle preview"
```