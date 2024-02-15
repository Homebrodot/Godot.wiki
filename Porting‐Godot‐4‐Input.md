# Overview
Implementing input is a mostly freeform system in Godot 4; *most* of the platform code could be doing pretty much anything, *as long* as it updates the `Input` singleton.

## Input singletone API:
`joy_button(int p_device, JoyButton p_button, bool p_pressed)`
* Processes an input from a joypad device.
* Params:
  * `p_device`: The ID of the input device being processed
  * `p_button`: A value corresponding to an entry in the `JoyButton` enum, found in `core/input/input_enum.h` (as of writing this)
  * `p_pressed`: Whether the button is pressed (true) or not (false).

# What MUST Be Implemented

* A function to process inputs, which should probably be run every loop within `OS:run()` for your platform.
* Your input system must talk to the `Input` singleton for Godot to process inputs. 

# What Is Optional

* Implementing more than one input type (eg. keyboard and joypads)