# Overview
The `HEGoAPI` class is a singleton which is used to start and stop Houdini sessions, as well as tracking session data under the hood.
# Functions
* `void start_session()` starts or connects to a Houdini session. This is called when pressing the Start Session button in the Control widget. It also connects to an existing session if present, so if you want to use session sync, simply open Houdini ahead of time, go into the Houdini Engine SessionSync tab and start a named pipe session, then press the button(or call the function) and you'll hook into the open Houdini session to see what happens under the hood
* `void stop_session()` stops the current session
# Example usage(GDScript)
```gdscript
func _on_start_session_pressed():
    HEGoAPI.get_singleton().start_session()
    pass
```