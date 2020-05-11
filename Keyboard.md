Keyboard Object Class allows for keyboard functionality, this is not a limited object which means you can have an infinite amount of this object per world. Represents the keyboard of a player. It's best if there is only one copy of this object however, as `Waterfall.lua` is always updating a select amount of instances such as `Mouse` Object Class.

***
## Properties

| Index | Type | Description | Edit Mode |
|---|---|---|---|
| Confined | Boolean | Determines whether or not the mouse will be stuck inside the window | Read+Write |
| Visible | Boolean | Determines whether or not the cursor will be visible inside the window | Read+Write |
| Hit | Vector | Shows the position of the mouse inside the window | Read |
| Target | Data Object | References to an object that the mouse is pointed at. WIP | Read |

***

## Methods
### Move(x, y)
| Parameter | Type | Optional |
|---|---|---|
| x | Number | No |
| y | Number | No |

Moves the mouse position to any x and y position within the window <br></br>
**Returns:** None

## Ripples
### Moved(x, y, dx, dy)
| Argument | Type | Description |
|---|---|---|
| x | Number | x position of the mouse |
| y | Number | y position of the mouse |
| dx | Number | Velocity of the x position of the mouse |
| dy | Number | Velocity of the y position of the mouse |

Triggers when the mouse is being moved

### Idle(x, y)
| Argument | Type | Description |
|---|---|---|
| x | Number | x position of the mouse |
| y | Number | y position of the mouse |

Triggers when the mouse is being idle

### WheelMoved(x, y)
| Argument | Type | Description |
|---|---|---|
| x | Number | Direction of the scroll wheel on the x-axis |
| y | Number | Direction of the scroll wheel on the y-axis |

Triggers when the scroll wheel is being moved up, down, left, or right.

### ButtonDown(x, y, button, presses)
| Argument | Type | Description |
|---|---|---|
| x | Number | x position of the mouse |
| y | Number | y position of the mouse |
| button | Number | Corresponding mouse button number that was pressed |
| presses | Number | How many times the same button has been pressed consecutively |

Triggers when a mouse button is being pressed

### ButtonUp(x, y, button, presses)
| Argument | Type | Description |
|---|---|---|
| x | Number | x position of the mouse |
| y | Number | y position of the mouse |
| button | Number | Corresponding mouse button number that was pressed |
| presses | Number | How many times the same button has been pressed consecutively |

Triggers when a mouse button is being released