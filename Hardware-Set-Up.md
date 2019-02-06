Connect the Riddle&Code Secure Elemnt to 
* [Arduino](https://github.com/RiddleAndCode/go-cryptoauthlib/wiki/Hardware-Set-Up#arduino-uno)
* [Raspberry Pi](https://github.com/RiddleAndCode/go-cryptoauthlib/wiki/Hardware-Set-Up#raspberry-pi)
* [STM32](https://github.com/RiddleAndCode/go-cryptoauthlib/wiki/Hardware-Set-Up#connect-secure-element-to-stm32-discovery-iot-board)


## Arduino UNO

The RnC Half-Bean is an I2C ready flexible circuit board combining a crypto chip with an active NFC transponder. Any connected MCU can talk to both ICs - to the crypto IC and to the NFC IC - over the I2C bus.

The NFC transponder enables besides the I2C bus also a direct RF communication with the crypto chip.

To connect an Arduino Uno to the Half-Bean the 3.3V, GND, SDA, and SCL pins have to connect to each other. To avoid capacitance problems on the I2C bus the connection between the devices should be as short as possible.

The connection logic follows the [PIN connection](imgs/halfbean_uno_connect.png) as shown:

![PIN connections](https://github.com/RiddleAndCode/RnCAtmelCrypto/blob/master/imgs/halfbean_uno_connect.png)


## Raspberry Pi

Connect the secure element onto the Raspberry Pi board by linking it to the I²C pins according to the image

<img alt="Riddle&Code secure element on Raspberry Pi"
       src="https://github.com/RiddleAndCode/EClet/blob/master/doc/CryptoBerry.png?raw=true"/>


---

Riddle&Code built a new hardware secure element.

<img alt="Riddle&Code Secure Element"
       src="https://github.com/RiddleAndCode/EClet/blob/master/doc/IMG_0416.jpg?raw=true"/>

The Hardware folder has an example board layout. This software will also work on the [CryptoCape](https://www.sparkfun.com/products/12773).


## Connect Secure Element to STM32-Discovery-IoT Board
---

The Secure Element was built with a dual purpose in mind. To extend all Arduino UNO R3 pin compliant Amker boards and all Raspberry Pi pin compliant boards. Accordingly one has to take care to use the right one.

To avoid mixing the pins up a basic distinction was made. Female pins are connectors to Raspberry Pis and male connectors are pins to be connected Uno R3 compliant devices. The STM32L475 belongs to the Arduino group of boards. The pin connection scheme is as follows:
     
<img alt="Raspberry Kernel I2C Confirmed"
     src="https://github.com/RiddleAndCode/ECLet_STM32/blob/master/images/secure_element_2_stm32_iot_discovery.png"/>
     
 Check that your connected board looks like this:
     
<img alt="Raspberry Kernel I2C Confirmed"
     src="https://github.com/RiddleAndCode/ECLet_STM32/blob/master/images/IMG_0423.jpg"/>
     
     

