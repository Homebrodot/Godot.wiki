# Overview
Implementing input is a mostly freeform system in Godot 4; *most* of the platform code could be doing pretty much anything, *as long* as it updates the `Input` singleton.

## Input singleton API:
* Enumerator values can be found in `core/input/input_enum.h` (as of writing this)
* The input singleton itself is in `core/input/input.h`. **Do not** call the `Input` class for the API directly: Instead, grab a pointer to the singleton via `Input:get_singleton()` and call the functions of that.

`void joy_button(int p_device, JoyButton p_button, bool p_pressed)`
* Processes a standard button input from a joypad device.
* Parameters:
  * `p_device`: The ID of the input device being processed
  * `p_button`: A value corresponding to an entry in the `JoyButton` enum
  * `p_pressed`: Whether the button is pressed (true) or not (false).

`void joy_hat(int p_device, BitField<HatMask> p_val)`
* Processes d-pad inputs from a joypad device.
* Parameters: 
  * `p_device`: The ID of the input device being processed.
  * `p_val`: A bitfield `HatMask` value representing which direction(s) are being held down.

`void joy_axis(int p_device, JoyAxis p_axis, float p_value)`
* Processes an axis input on a joypad device.
* Parameters: 
  * `p_device`: The ID of the input device being processed.
  * `p_axis`: Which axis is being processed, based on the `JoyAxis` enum.
  * `p_value`: The new value of the axis being processed.

# What MUST Be Implemented

* A function to process inputs, which should probably be run every loop within `OS:run()` for your platform.
* Your input system must talk to the `Input` singleton for Godot to process inputs. 

# What Is Optional

* Implementing more than one input type (eg. keyboard and joypads)