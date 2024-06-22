Quick notes on how to interface with the buttons supplied with the DG-Lab Coyote Powerbox 3.0 version. These are based on experimentation in June 2024, and not the official docs which hopefully exist in the future, and they could change this at any time.

## Connection

* Push the little button at the back to turn on the button, then push and hold until the lights flash between blue and white
* At this point the button will advertise itself on bluetooth
* In scanning code look for something with name matching "46L120100" and connect to it
* Connect to service "180c"
* Connect to characteristic "150a" for transmitting, and "150b" for receiving
* Set up a subscription (notification) on 150b.  Note at least with NimBLE you need to tell the notification to respond on write (an option to the subscribe function)
* After subscribing you'll get a notification from 150b of 53 00 xx xx xx xx xx (the xx are the last part of the button MAC)
* You now need to send something to stop the pairing mode and flashing lights. Until you do this letting go of the button will cause it to disconnect.

## Enable press notifications

* Send a command which tells the button to notify us when conditions are met. Sending 50 01 01 01 00 00 00 00 00 00 00 00 00 00 00 00 00 will make the button notify us on presses and releases. You can also set the 5th byte to 01 if you want to invert push/release notifications (i.e. you get notified of a push when the button is released). You can also set the 6th byte to 01 if you want to get a notification every second the button is held.
* You'll get a notification from 150b of 51 01 01 xx that the command was okay. The last byte is probably the battery level (64=100%)

## Trigger events

* Triggering (Pushing the button) will cause a notification from 150b of 5a 01 01 00, releasing 5b 01 01, longpress 5c xx...
* The third byte is 01 for buttons and 02 for other trigger types

## Changing the LED colours

* Sending command 70 xx to 150a will cause the LEDs to light and change colour.
* 00 off 01 yellow 02 red 03 purple 04 blue 05 cyan 06 green 07 white

## Notes

* It's the powerbox that connects to the remote, not the phone app, and there's various powerbox commands to tell it to pair with accessories
* The button has other modes such as triggering on accelerometer or external input, not documented here