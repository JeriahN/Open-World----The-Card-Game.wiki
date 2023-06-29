# Open World // The Card Game

[https://github.com/JeriahN/Open-World----The-Card-Game](https://github.com/JeriahN/Open-World----The-Card-Game)

## Modding

This game was made to make modding it easy, the values of every card is just a initial value in javascript and mostly everything in the game is based on an easily modifiable variable. All game events are also based on modular functions and are code from a card

### Card JSON Structure

```json
[
	{
    "name": "World",
    "description": "The great world of cards",
    "maxQuantity": 1,
    "rarity": "Legendary",
    "type": "World"
  }
]
```

### Name

The card name is the Title, ID and Class the card will be applied in the menu and when placed in the world, it is how other cards will be able to call it and how styles will be applied in a custom stylesheet, it is case sensitive and if you use a space in the title of a card, it will be turned into a dash, if there is a dash in the title, it will be displayed as a space in the card, it will still be referenced with a dash in code.

```json
[
  {
	  "name": "Open-World"
  }
]
```

This will be displayed as `“Open World”` on the card and can be called as `“Open-World”,` it is recommended to apply the css class with `“.card”` or .`”placed-card”` before it so the class would not affect anything else if it had css with the card name improving compatibility, a class would look like:

```css
.Open-World {
	background-color: "red";
}

.card.Open-World {
	background-color: "green";
}

.placed-card.Open-World {
	background-color: "blue";
}
```

Or could be called from javascript like:

```jsx
openWorld = document.querySelectorAll(".Open-World");
```

### Description

The description is the text that will be displayed under the card telling the user something about the card or something related, it can be whatever the Developer decides it to be and can contain special characters such as an exclamation mark.

```json
[
	{
		"description": "Oh how the mighty have fallen!"
	}
]
```

### Max Quantity

The max quantity (`maxQuantity`) is the amount of cards the user starts with, if it is `0`, the user will not start with it, any other, they will start with that amount.

```json
[
	{
		"maxQuantity: 0
	}
]

[
	{
		"maxQuantity: 3
	}
]
```

### Rarity

The `rarity` is how rare the card is, how often it will spawn or how often it is found, there are different levels of rarity from `Common`, `Uncommon`, `Rare`, `Super Rare`, `Epic`, `Legendary` and `Shadow`. `Shadow` cards are admin/cheat cards usually not accessible to the user and `Legendary` are extremely powerful cards and there is only one of each. `Common` cards are usually  cards found in nature in unlimited amounts, uncommon is occasionally found in nature but is usually crafted, and `rare` is usually crafted and found as treasure. `Epics` are usually final crafts and found as boss treasure this is the same in `multiplayer - a planned function`.

| Rarity | Where it is found | Quantities |
| --- | --- | --- |
| Common | Often found in unlimited amounts in nature. | Unlimited as they are natural cards found in nature. |
| Uncommon | Uncommonly found in nature and usually crafted. | Usually unlimited as they are crafted from common cards and found in nature. |
| Rare | Usually crafted, collected from enemies, creatures and found as treasure. | Usually unlimited as they are collected and found from treasure. |
| Super Rare | Usually found as treasure and crafted as super weapons and materials from materials. | Usually unlimited as they are found as treasure and crafted. |
| Epic | Usually found as boss treasure and as super powerful final items from boss treasures. | Usually found in super limited quantities as they are difficult to collect |
| Legendary | Extremely powerful cards often crafted from extremely rare loot collected from bosses and final items - usually epics. | Usually only one card per world |
| Shadow | Unaccessible to players, used by admins and cheats in creative mode to trigger in game events, collect cards usually not collectible and spawn items/creators. | Usually found as only unlimited or 1, now where in between as they are cheat cards. |

### Example Card

`Name`: World

`Description`: The great world of cards

`Max` Quantity: 1

`Rarity`: Legendary

`Type`: World

![Screenshot 2023-06-29 at 12.38.07 PM.png](https://raw.githubusercontent.com/JeriahN/Open-World----The-Card-Game/main/Images/UI/Screenshot_2023-06-29_at_12.38.07_PM.png)


### Type

There are many different card types in Open World, some of them can include the most common, `Nature` and `Materials` as well as some other ones such as `Environment`, `Building`, `Weapon`, `Special`, as more rare ones like `World`. `Nature` and `Environment`, are commonly throughout the world as well as `Materials`, `Materials` can be many different things such as `sticks`, that just spawn on the ground and can be collected from `trees`, an `Environment` card. `Weapons` are cards collected from loot and crafted from materials, `Specials` the same.

### Crafting