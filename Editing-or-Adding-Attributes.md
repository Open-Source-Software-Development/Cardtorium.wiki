# The Attribute System

In order to prevent having to code new logic for each card added to the game, Cardtorium's attribute system allows logic for one card to be reused for another. Each card in the game has a list of attributes associated with it that modify the in-game behavior of the card. For instance, a card intended to be used in a support role might have an attribute which buffs nearby troops.

Each type of card (troop, building, and spell) has a different set of attributes (i.e., a spell attribute cannot be placed on a troop card). Within a single type of card, each attribute is given a unique ID to differentiate it from the other attributes. This ID is used to generate an `Attribute` object when a card is placed on the board.

## The Attribute Class

The `Attribute` class (code located at [Classes/attribute.gd](https://github.com/Open-Source-Software-Development/Cardtorium/blob/main/Classes/attribute.gd)) contains data which is universal to every attribute, whether troop, spell, or building. To create a new attribute object, the code first needs an attribute ID, and the type of card being created. It then looks for the file `Attributes/Data/{Card_Type}/attribute_{id}.tres` to fill out the attribute object. For example, the data for the dash attribute is located at [Attributes/Data/Troops/attribute_0.tres](https://github.com/Open-Source-Software-Development/Cardtorium/blob/main/Attributes/Troops/Data/attribute_0.tres).

TODO: Explain how to create new .tres files when adding attributes

## Important Note: Saving the Game

When creating logic for an attribute, whether that be a `TroopAttribute`, `BuildingAttribute`, or `SpellAttribute`, any class-level variables used
in the script *must* have the `@export` annotation. When the game is saved, any variables which do not contain the `@export` annotation are ignored.
In order for your attribute to work properly if the game is saved and then loaded, make sure to add the annotation.

## The TroopAttribute class

The logic for troop attributes is determined by the `TroopAttribute` class, located at [Classes/troop_attribute.gd](https://github.com/Open-Source-Software-Development/Cardtorium/blob/main/Classes/troop_attribute.gd). This class contains empty methods, which instances of the class can override to change a Troop's behavior. For example, by changing the `calc_move_cost` function, an attribute can change the movement penalties that a troop receives from moving over certain terrain.

To create a new TroopAttribute object, the code needs an attribute ID. It then looks for the file `Attributes/Logic/Troops/attribute_{id}.gd` to implement the TroopAttribute object. For example, the logic for the dash attribute is located at [Attributes/Logic/Troops/attribute_0.gd](https://github.com/Open-Source-Software-Development/Cardtorium/blob/main/Attributes/Troops/Logic/attribute_0.gd).

When writing logic for a new attribute, or for an attribute that hasn't implemented logic yet, you must first create a file with the naming convention above, and start the file with the line
```
extends TroopAttribute
```
From there, you should override one of the methods in the `TroopAttribute` class. Which method you override depends on the behavior of the attribute. To understand how the different methods are used, see the documentation comments in [Classes/troop_attribute.gd](https://github.com/Open-Source-Software-Development/Cardtorium/blob/main/Classes/troop_attribute.gd), and look at the source code for attributes which are similar to your idea. You can also see where the methods are run by looking at the source code for the Troop object (found at [Classes/troop.gd](https://github.com/Open-Source-Software-Development/Cardtorium/blob/main/Classes/troop.gd)) and looking for parts of the code which take the form
```
for attribute in attributes:
    var output = attribute.method()
    ...
```