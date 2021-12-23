Configures the driver assist mode for Mousr. 

Driver assist tells Mousr whether to adjust Mousr's movement based on the expected floor type.

This should be sent as part of [[Mousr initialization]].

The second byte of the message enables/disables driver assist (1/0)
The third byte of the message sets the floor type:
* 0 = bare floor
* 1 = carpeted floor