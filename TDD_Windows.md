Window Classes

Window -

The base class. Contains a basic bounds rect and draw call. Not intended to be a function class on its own.

WindowDraggable - 

Inherits from Window. Contains functionality to move with the mouse while the mouse button is held down. Contains two floats to store the difference between the window position and mouse position to ensure window position stays relative to the mouse instead of being directly set.

BuildingWindow - 

Inherits from Window. Contains a vector of ButtonSelectBW buttons, and functionality to resize itself based on how many buttons its initialised with. One button is stored as 'hovered', set the same button in the vector to its hovered state, and all others to not. When a click happens, the hovered button's event triggers and the window's renderable bool is set to false.

OptionBarWindow -

Covered in OptionBar