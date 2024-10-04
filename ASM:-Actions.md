For Actions we generally work with these functions:
- SetStatus/AirSetStatus: Runs first, used for variable initialization. This is what sets the state itself so can be used for more specific things like not changing to the state at all.
- ProcUpdate: 
- ProcInterrupt:
- ProcPhysics: Deals with physics. At most times it's either directly a generic physics function or a function that decides which generic function to use based on circumstances (e.g. aerial vs grounded should use different generic functions. If you're reusing the same ProcUpdate for both grounded and aerial versions of the same Action, the correct function must be used)
- ProcMap ("Collision"): 

These functions can be `0x0` in case they're not needed for that state.

Common actions (normal moves, states like idle, run, down tilt, etc share these functions. Because of that, it's not possible to edit those functions by default since it would affect all characters. See https://github.com/VetriTheRetri/ssb-decomp-re/blob/main/src/ft/ftcommon/ftcommonstatus.h#L3808