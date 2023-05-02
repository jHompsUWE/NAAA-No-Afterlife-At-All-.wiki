Button classes

Button -

The base class.
Has virtual basic draw call.
Has functionality to check if the button is pressed by checking the button bounds, the mouse position, and the mouse state. Result is expressed in 'Pressed' Boolean value.
Contains a button name stored as a string, an event type that can be called when the button is pressed, and two setter functions to change the value of these.

ButtonToggleWindow -

Inherits from Button. A button made for toggling the 'renderable' bool of a 'Window' (or class that inherits from Window) instance.
Contains a pointer to a Window instances, a setter to change this, and a 'Toggle' function that swaps the value of the Window's renderable bool.

ButtonOpenBW - 

Inherits from Button. Button Open Building Window. Has similar functionality to Button Toggle Window, but is distinguished in the way it is used by the remote.

ButtonSelectBW - 

Button Select Building Window. Does not have function for detecting clicks, as this is handled by the BuildingWindow it is a member of. Has TextObjects to be replaced by the name of a ButtonOpenBW, and functionality to change colour to denote currently being selectable.

OptionBarButton - 

Covered by TDD OptionBar