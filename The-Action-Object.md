# Actions

An action is defined to be something a unit can do that is neither a movement nor an attack. This is a very broad definition, encompassing everything from claiming territory to healing nearby units. When a unit is selected, the actions it can perform are displayed as buttons on the action bar at the bottom of the screen. Each action button has a title, and a description that is revealed on mouse hover.

## The Action Object

Every action that a unit can take is represented by an `Action` object, which is defined at [Actions/action.gd](https://github.com/Open-Source-Software-Development/Cardtorium/blob/main/Actions/action.gd). These objects are stored in an action array, which is filled every time a unit is selected and cleared when a unit is deselected.

When a unit is selected, each button in the action bar corresponds to a different action object. The `Action.name` and `Action.description` member variables determine what text is displayed on the button. 

Most actions on a unit are added by attributes attached to that unit. For more on attributes, see [this page](https://github.com/Open-Source-Software-Development/Cardtorium/wiki/Editing-or-Adding-Attributes).

## Two Types of Action

In Cardtorium, there are two different types of actions: immediate actions, and input actions. Immediate actions can execute as soon as the action button is pressed, whereas input actions require the player to choose a tile for the action to run. For example, claiming territory is an immediate action, since it can take place as soon as the Claim button is pressed. On the other hand, the doctor attribute's healing ability is an input action, since after the action button is pressed, the player must select which troop they want the action to heal.

## Creating an immediate action

The process for creating an immediate action takes the following form:
```
func test_function():
    ...

func build_action() -> Action:
    var action = Action.new()
    action.setup(game, test_function)
    action.name = "Test Action"
    action.description = "Description for a test action"
    return action
```
First, you create an empty `Action` object. Then, you use the `setup` function to connect the action to whatever function you want it to run. Finally, you manually set the name and description of the attribute. 

When this action is executed, it will run `test_function()`.

## Creating an input action

The process for creating an input action takes the following form:
```
func test_function(tile: Vector2i):
    ...

func get_valid_tiles() -> Array[Vector2i]:
    ...

func build_action() -> Action:
    var tiles: Array[Vector2i] = get_valid_tiles()
    if not tiles:
        return null
    var action = Action.new()
    action.setup(game, test_function, tiles)
    action.name("Test Action")
    action.description("Select a tile and run test_function")
    return action
```
In order to create an input action, you have to tell the input object what tiles the player is allowed to select. In the sample code, we created a function called `get_valid_tiles` which returns an array of position vectors corresponding to the allowed tiles. Similarly to creating an immediate action, we now pass `game` and `test_function` to the `Action.setup` function. However, now our `test_function` takes a position vector as input, and we also need to pass the valid tiles array to the `setup` function. Once that is done, simply set the name and description of the action as usual.

When this action is executed, it highlights the tiles on the board which correspond to the `tiles` array in the code above. When a player clicks on a tile, and that tile's position vector is in `tiles`, then the action runs `test_function` with the position that the player clicked as input.