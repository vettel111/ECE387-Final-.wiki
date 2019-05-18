## Arduino RFID & Bluetooth Servo Lock

### ECE 387 Final report

### Zhiyun Deng


### Introduce:
Traditional lockers in the Gym are using key, which is not very convenient. So, in this project I designed a RFID (radio frequency identification devices) lock system, which can open the locker with IC card or chip. Besides, this locker system able unlock on a computer or mobile phone by using Bluetooth. This designed can solve the problem of forgetting to bring the key, and also let service staffs can help their guest to unlock the locker at the front desk without moving.

### Prototype :

![Circuit connection](https://github.com/vettel111/ECE387-Final-/blob/master/ECE387%20Circuit%20connection.jpg?raw=true)
The Figure above is the demo I build. When we use ID card or Bluetooth to unlock the locker, If he lock is successfully unlocked, the green light will illuminate, and Servo model will turn 180 degree; If the unlock fails, the red light will illuminate and the buzzer will sound.

### Sensors and Controls
* RFID
![](https://images-na.ssl-images-amazon.com/images/I/61H2HVrbU2L._SL1010_.jpg)

An RFID system consists of two main components, a transponder or a tag which is located on the object that we want to be identified, and a transceiver or a reader.
The RFID reader consist of a radio frequency module, a control unit and an antenna coil which generates high frequency electromagnetic field. On the other hand, the tag is usually a passive component, which consist of just an antenna and an electronic microchip, so when it gets near the electromagnetic field of the transceiver, due to induction, a voltage is generated in its antenna coil and this voltage serves as power for the microchip.

* Bluetooth Module and app control

This part in an android or computer controlled Arduino Buletooth servo door-lock, basically it's a door lock that is locked or inlocked using an Android app that controls a servo via bluetooth. There are 1k ohm and 2k ohm resistor for Bluetooth modules divider circuit. When we open the app, the app tells the Arduino to unlock the door by sendind a command by the Bluetooth module. The Arduino recives the command and unlock the locker, and after the few second the , the lock will reset.

### Result:

Working Video: https://youtu.be/fjalfnmXwZE

### components & Costs:

* Arduino UNO *1 :$11.86

* Servo Module *1 :$1.7

* RFID Sensor*1 :$5.49

* HC-05 6 Pin Wireless Bluetooth RF Transceiver Module *1 :$8.49 

* LED * 2:$0.5

* Buzzer*1 :$0.5

* Breadboard *2 :$3

* Jumpers: $2

### Total: 37.54



