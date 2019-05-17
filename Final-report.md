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


### Result:

### components & Costs:

* Arduino UNO 

* Relay Module 

* RFID Sensor 

* Solenoid Lock 

* LED 

* Buzzer 

* Breadboard 

* Jumpers
