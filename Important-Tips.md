BlocklyAts currently unfortunately does not have features for debugging plugins. So it can be difficult to debug runtime errors and unexpected behavior. Here are a few tips to help you avoid these errors in the first place. 

## Variables: Assign before use
It is recommended to assign all variables you defined with a meaningful value when the plugin loads. Reading an unassigned variables can cause runtime errors.

## Be careful around types
There are four major data types in Blockly: Boolean(true/false), Number, Text and List.

If you try to operate on incompatible types (for example, Number minus Text), Blockly's built-in type check will prevent you from doing so (the blocks won't stick together).  
Variables and Configuration (ini) items are the most problematic, since they can be of any type, and thus cannot and won't be checked. If you accidentally mixed incompatible types together in this way, runtime errors will rise.

As for Variables, please remember the type of values assigned to it.  
As for configuration items, BlocklyAts handles it this way:  
- If it's "true" or "false" (all lowercase), then it'll be Boolean.
- If it's numerical, then it'll be converted to Number.
- Otherwise, it'll be Text.

So you need to instruct your users to specify configuration items in the appropriate type.

## Meanings of handle values
In the BVE ATS Api, handle positions are represented by a single integer.
- Brake Notches  
0 is Release.  
Trains with hold brake: 1 is H1, AtsNotch is B1, AtsNotch+1 is B2.  
Trains without hold brake: 1 is B1, 2 is B2.  
Trains with automatic air brake: 0 is RELEASE, 1 is LAP, 2 is SERVICE and 3 is EMERGENCY.  
BrakeNotches is maximum service.  
BrakeNotches+1 is emergency. 
- Power   
0 is off, 1 is P1, PowerNotches is maximum power.
- Reverser  
1 is forward, 0 is neutral, -1 is backward.
- Const Speed Device  
0 is turn off, 1 is turn on, 2 is keep current status.

## Move handles
Handles can only be "moved" in the Elapse event. The movement only affects  a single frame, so if you don't set it again the player's command will be applied again on the next frame.  
Sound and panel statuses are preserved between frames, in contrast.  
Using the "Move handle" block does not affect the value of the "Handle position" block.  

## Meanings of Initialization mode  
When game starts a integer is passed to the plugin.  
-1: Ats On, maximum service applied; 0: Ats On, emergency applied; 1: Ats Off, emergency applied.

## HornBlow
For music horn, the event is triggered when it starts playing and stops playing.
For other horn, it is only triggered when it starts playing.