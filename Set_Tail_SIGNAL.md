Configures the tail mode for Mousr. 

The tail mode controls what Mousr does when a [[Flick_SIGNAL]] command is sent as part of a [[ROBOT_POSE]] message.

If no tail signal is set, a [[RESETTAIL_FAILINFO]] message will be sent.

This should be sent as part of [[Mousr initialization]].

The second byte of the message contains the tail mode:
* 0 = Bounce
* 1 = Flick
* 2 = Chase
