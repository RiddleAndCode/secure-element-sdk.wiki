
Status
---
This step by step guide is structured in such a way that it is easily understandable. 
A more advanced user should be able to do a few steps at once.

Releases
-----

This is the repo you will have to clone to your RPI [here](https://github.com/MicrochipTech/cryptoauthtools)

Building
----

1.	Flash raspbian buster lite onto an SD card
2.	Insert SD card into RPI4
3.	Plugin preprovisioned SecureElement on correct Pins of RPI4


<img alt="Riddle&Code secure element on Raspberry Pi"
       src="SE_connection_to_RPI.png"/>

4.	Power on RPI4
5.  raspberry login: pi
6.  Password: raspberry
7.	Activate network via: sudo raspi-config
8.	Activate i2c via: raspi-config
9.	Activate ssh
8.	sudo apt update
9.	sudo apt upgrade
10.	sudo apt install -y i2c-tools cmake git libusb-1.0-0-dev libudev-dev python3-pip
11.	Test with crypino connected i2c via: i2cdetect -y 1 
12.	This has to show that address 50 and 60 are active
13.	git clone https://github.com/MicrochipTech/cryptoauthtools.git
14.	cd cryptoauthtools/
15.	sudo pip3 install cryptoauthlib
16.	cd /python/examples
17.	sudo pip3 install -r requirements.txt

Test if communication with SE is working:
1.	cd cryptoauthtools/python/examples
2.	python3 sign_verify.py -i i2c
3.	This is the result:

<img alt="Public key verification example"
       src="verify_example.png"/>


