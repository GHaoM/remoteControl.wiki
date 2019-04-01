**Welcome to the remoteControl wiki!**

**In this page, you are going to know some basic ideas about the remote control. The process steps and cost are also covered down below!**

# Let's check the units list first!

![](https://github.com/GHaoM/remoteControl/blob/master/IMG_0802.JPG)

To repeat the project, you may need a buzzer(or a buzzer module like I used), a flame sensor, some wires and development board with bread board(I used Arduino Nano)

For testing the IR, I used a LED, a resistor and a button.

![](https://github.com/GHaoM/remoteControl/blob/master/IMG_0804.JPG)

Then do the connection job and upload the verified code. 

![](https://github.com/GHaoM/remoteControl/blob/master/IMG_0796.JPG)

In the same while, you could hear the continuous tone from the buzzer. The flame sensor or IR sensor reflects around 400-900 on the serial monitor. For the convenience of the test, I declare the value to 1000. If I cover the sensor, the value is going to rise to 1000 and more. And the beep sound appears which is to make a reflection about detecting the signal.

![](https://github.com/GHaoM/remoteControl/blob/master/IMG_0800.JPG)

Now, we need to simulate the signal. Since I just used the power of the board, we could say it is separated from the whole system. 

![](https://github.com/GHaoM/remoteControl/blob/master/IMG_0797.JPG)

and the serial monitor

![](https://github.com/GHaoM/remoteControl/blob/master/IMG_0799.JPG)

#Summary

The detection of the signal can be declared as the successive sound. If the remote control did not find the signal, the system would keep silence or make a tone which is much lower than the beep sound and continuous sound.

# Cost

Arduino Nano and breadboard             $2
IR sensor or Flame sensor               $3
buzzer                                  $1
wires, resistors, button and led        $1.5




