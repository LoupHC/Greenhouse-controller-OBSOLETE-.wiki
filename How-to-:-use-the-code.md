## Libraries
In order to get the code to work, you'll have to copy the following libraries in the library folder:
(Manual installation : https://www.arduino.cc/en/Guide/Libraries)

- DS3231 (for the real time clock used in this project)
- OneWire and Dallas_Temperature (for the DS18B20 temperature sensor used in this project)
(or SHT1X if you you want to use a temperature/humidity type of sensor but humidity based functions are not yet included)
- LiquidCrystal_I2C (to communicate with the I2C LCD display)
- TimeLord (for astronomical calculations of sunrise ans sunset and DST(day saving time))
- Greenhouse (A custom library to retrieve and program controller's parameters from/within EEPROM memory)

Tested versions are available in this repository.

## Organize
Before you upload the code for the first time, you'll need to carefully plan your control protocol.
1. How many timezones do you need
2. What are your outputs
3. What pins are used for each sensors and outputs
4. What are the parameters for your timezones and your outputs

## How many...



## Parameters

To set the parameters of your control routine, you'll need to : 
1. Uncomment(remove the "//") the defineX() functions (definePrograms, defineRollups...) in the setup function. 
2. Bring your modifications (details below) and upload the sketch in the Arduino 
3. Put back the comment markers("//") and upload the code once again 

If you skip step 1, you'll have random data assigned by default for each parameters, which could be pretty hazardous.
If you skip step 2, well, nothing will happen.
If you skip step 3, you'll be unable to change the default parameters.

### Timezones

### Rollups

### Fans
To program a fan, you'll need to define three things : 
- A modificator : Determine how many degrees above (or under) your target temperature are needed to activate the
fan.
Exemple : I want the fan to start if the temperature gets 2 degrees hotter than my target temperature (ex. 24C)

- An hysteresis : Once the fan has started, it will stay active until a certain drop of temperature is reached.
Exemple : If hysteresis is set to 1, and modificator is set to 2, and target temperature is set to 22C:
     -> The fan will start at 24C.
     -> The fan will stop at 23C.

- An optional security option : This option is a special one to prevent greenhouse implosion (no jokes) if you're using a negative ventilation system (air is blow from inside to the outside). It adds an extra precaution by necessiting a contact from a magnetic or limitswitch in order to activate the fan. The switch is installed at the top of the motor's run, so it physically ensure the rollups are open before activating the fan. Choose true or false.

Syntax of the programming function is: 
defineFan(number of the item(max. 2), modificator, hysteresis, safety);

This should looks like : 
defineFan(1, 2, 1, true)

### Heaters
To program a heater, you'll need to define only two parameters, which :
- A modificator : (same logic as fans)
- An hysteresis : (opposite logic than heater) Once the heater has started, it will stay active until a certain rise in temperature is reached.
Exemple : If hysteresis is set to 1, and modificator is set to -3, and target temperature is set to 22C:
     -> The heater will start at 19C.
     -> The heater will stop at 20C.

Syntax of the programming function is: 
defineFan(number of the item(max. 2), modificator, hysteresis);

This should looks like : 
defineHeater(1, -3, 1)


## Pinout
The second step is to define 


Like any arduino sketch, the code is split in two main functions : setup and loop.

In the setup function, the course of action is the following.
1. Initialization of serial communication, lcd display and astronomical calculation.
2. Definition of timezones and outputs parameters (if they're not already loaded in EEPROM memory).
3. Initialization of global variables (sunrise, sunset, time, temperature)
4. Initialization of outputs and inputs
5. The first display on the LCD screen






