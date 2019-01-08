
The project consists of making a proximity radar, for this first an approach was made,

Check the distance of objects
Is it within the range to notify?
Yes
,Launch visual and sound alarm
,Continue
,Do not
,Continue
The algorithm of the visual and sound warning system would be as follows.
Is it in green zone?
Yes
,Turn on green LED
,Emit sound 1
,Go out
,Do not
Continue
Is it in the yellow zone?
Yes
,Turn on yellow LED
,Emit sound 2
,Go out
,Do not
,Continue
Is it in the red zone?
Yes
,Turn on red LED
,Emit sound 2
,Go out
,Do not
,Continue

To see the knowledge acquired from work and learn in this work, this approach has been applied in Arduino.

To detect the movement, it has used a motion sensor (HC-SR04), with this sensor the distance to which it refers to the object has been detected. This is the information that can be obtained on the program site, but not on the line. With the buzzer he has learned to generate different sounds with the same sound, but changing the frequency of the sound.
