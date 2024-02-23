Welcome to the LED-Poi wiki!

# Protocol
## Message - PC -> Arduino/Sender
1. byte: mode


    **0** - Video Light Mode Manual (HW Buttons)

    **1** - Video Light Mode Remote (Serial Cmds)

    **2** - Picture Mode 

    **3** - Battery Level / Signal Strength Test


2. byte: receiver_id
3. byte: picture_hue
4. byte: saturation
5. byte: value_brightness
6. byte: velocity

## Message - Arduino/Sender -> LED Poi (Teensy)

1. byte: mode
2. byte: picture_hue
3. byte: saturation
4. byte: value_brightness
5. byte: velocity

# Functions
## Video Light Mode (HSV)
    
Control LED Pois manually by sending Hue Saturation Value (HSV) to each receiver individually.

## Picture Mode

Control LED Pois by sending picture number, brightness and velocity values.

## Battery Level and Signal Strength Test

Send empty message, count ACKs and read voltage values from ACK Payload.
