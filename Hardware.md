# Danube Fanfare Hardware

## Power Considerations

We have a bit of a problem. "That MP3 player" can be powered with anywhere between 3.3V and 5V. If we want to build a universal replacement, we have to be able to digest both. The ESP takes either 5V, which it transforms down to 3.3V, or directly 3.3V on the respective pin. USB, if connected, will provide 5V. And while the amp on the BFF, according to the datasheet, is happy with anything between 2.7V and 5V, it is hooked up to the 5V input on the ESP32. We need to supply power from the VIN pin to the ESP32 (choosing the correct pin) and the amp (choosing the 5V input pin) and not blow up if someone connects USB.

The ultrasimple version solves this problem by
* assuming VIN is 3.3V
* routing this to the 5V input pin (no harm to the ESP) to supply the amp
* protecting the 3.3V pin against 5V USB power using a diode.

The other version(s) use a jumper or switch to specify input voltage, and route accordingly.

## Ultrasimple Version

This is just about the simplest version possible. It can be set up on a piece of protoboard in 10min. It will work on the Bavarian Builders' D-O mainboard, for example, and other boards supplying 3.3V. 

### Notes
* **Make absolutely sure that the board you are plugging this into supplies 3.3V**, not 5V, or the ESP will blow up.
* Essentially, just connect the RX/TX
pins, GND, 3V3, and a diode from 3V3 to 5V. 
* No PWM outputs here, and no level adaption for the BFF's speaker signal either.
* Proper boards with more features to come.

<center>
  <img src="https://github.com/bjoerngiesler/DanubeFanfare/blob/main/doc/DF%20Ultrasimple.png"</img>
</center>

## Official PCB
### Power supply selection
### Output pins
### Speaker-to-Line conversion