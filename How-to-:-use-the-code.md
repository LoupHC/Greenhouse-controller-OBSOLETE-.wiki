## Libraries
In order to get the code to work, you'll have to copy the following libraries in the library folder:
(Manual installation : https://www.arduino.cc/en/Guide/Libraries)

- DS3231 (for the real time clock used in this project)
- OneWire and Dallas_Temperature (for the DS18B20 temperature sensor used in this project)
(or SHT1X if you you want to use a temperature/humidity type of sensor but humidity based functions are not yet included)
- LiquidCrystal_I2C (to communicate with the I2C LCD display)
- TimeLord (for astronomical calculations of sunrise ans sunset and DST(day saving time))
- Greenhouse (A custom library to retrieve and program controller's parameters from/in EEPROM memory)

Tested versions are available in this repository.

## Main functions
Before you upload the code for the first time, you'll need to carefully plan your control protocol.
1. How many timezones do you need
2. What are your outputs: 
There is three kinds of outputs supported for the moment : fans, heaters and rollups. Each item has it's own logic.

To program a fan, you'll need to define three things : 

- A modificator : Determine how many degrees above (or under) your target temperature are needed to activate the
fan.
Exemple : I want the fan to start if the temperature gets 2 degrees hotter than my target temperature (ex. 24C)

- An hysteresis : Once the fan has started, it will stay active until a certain drop of temperature is reached.
Exemple : If hysteresis is set to 1, and modificator is set to 2, and target temperature is set to 24C:
     -> The fan will start at 26C.
     -> The fan will stop at 25C.

- An optional security option : This option is a special one to prevent greenhouse implosion (no jokes) if you're using a negative ventilation system (air is blow from inside to the outside). It adds an extra precaution by necessiting a contact from a magnetic or limitswitch in order to activate the fan. The switch is installed at the top of the motor's run, so it physically ensure the rollups are open before activating the fan.

To program a heater, you'll need to define only two parameters, which :
- A modificator : (same logic as fans)
- 

 If both sides are to open and close simultaneously, you only need to program one rollups. 




Like any arduino sketch, the code is split in two main functions : setup and loop.

In the setup function, the course of action is the following.
1. Initialization of serial communication, lcd display and astronomical calculation.
2. Definition of timezones and outputs parameters (if they're not already loaded in EEPROM memory).
3. Initialization of global variables (sunrise, sunset, time, temperature)
4. Initialization of outputs and inputs
5. The first display on the LCD screen






