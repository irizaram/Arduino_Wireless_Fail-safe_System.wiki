# Arduino Wireless Fail-Safe System Project  
  
Hello, and welcome to the "Arduino Wireless Fail-Safe System Project" wiki page!  
  
## Objective  
   The objective of this project is to create a system that removes a system from the power source remotely. That way, instead of attempting to stop a system by pulling it's plug, or by trying to input commands into a terminal, a simple switch would need to be activated. The difference in using this system in retrospect to that of the other methods may be a couple of seconds to a couple of minutes, but that amount of time can make all the difference. For example, while working at a car manufacturing company, a worker falls onto the assembly line, and is now in danger of being severely injured. One can attempt to run to a terminal and activate a kill-switch there, or someone else could use this wireless device, and stop the line completely. The life of the fallen worker can be saved much faster using this method. Please note that this project is still being worked on, so please, do not use this code as an actual fail-safe system. However, this code can be used for other uses, such as a remote control to a light source, or as a possible garage-door remote. The possibilities are endless.  
  
### Equipment  
   In this project, an LED will either light up or turn off due to the command given from the remote control. For this project, one will need:
- 2 Arduino UNO boards
- 2 NRF24L01 Transceivers with attachment wires
- 1 LED
- 2 10uF Tantalum Capacitor
- 2 0.1uF Capacitor
- 1 10kOhm Resistor
- 1 button/switch
- 1 9-Volt battery with Arduino adapter (Optional)
- Soldering iron and solder  
  
#### Procedure  
   The first crucial step to creating this project is to solder both the 10uF tantalum capacitor and the 0.1uF capacitor in parallel to each other to the VCC and GND terminals on the transceiver boards. The Arduino UNO is capable of supplying the proper amount of voltage to power the transceiver (3.3V), however the current isn't strong enough to operate the transceiver. Remember that a tantalum capacitor has polarity, so make sure that the positive end is soldered to VCC, and  
the negative end towards the GND terminal. This is may be difficult for some people to perform. If that's the case, please seek a professional to help solder these capacitros (I personally seeked help to solder my transceivers). Do this for both transceivers. After soldering the capacitors correctly to the transceivers, it's time to connect the transceivers to the Arduino board. Connect a wire to each terminal except the IRQ terminal. Then, create the following connections to the Arduino board:   
- VCC  terminal to Power 3.3V   Pin
- GND  terminal to Digital GND  Pin
- SCN  terminal to Digital ~10  Pin
- CE   terminal to Digital ~9   Pin
- MOSI terminal to Digital ~11  Pin
- SCK  terminal to Digital  13  Pin
- MISO terminal to Digital  12  Pin
  
*Note: Same connections are made for both Arduino Boards.  
  
   Once the connections are completed, it's time to create the transmitter and receiver circuits. To create the transmitter, connect one end of the switch to the 5V Power pin on the arduino board. Then, add the 100kOhm resistor to the opposite end of the switch, and to the Power GND pin. Then connect a wire between the resistor and the switch, and connect this wire to the Digital 8 pin. As for the receiver, connect the positive end of an LED to Digital Pin 6~, while connecting the negative end to the Power GND pin.  
  
   Now that both circuits have been created, it's time to move to the final step, which is to program both boards, and then, run the program. Download the appropriate code for each board. It is important to obtain the transceiver library code as well, which can be found on the [Arduino website.](http://playground.arduino.cc/InterfacingWithHardware/Nrf2401). After programming both boards, run both programs, and then open the terminal window for the receiver program. While the program runs, a status update will continuously be given about it's current status. If there have been no transmissions regarding an emergency system shutdown, the receiver will display "All Systems Normal". Not only that, but the LED will appear on. If the switch on the transmitter is activated, then the LED will turn off, and a new message will be displayed in the window, stating "WARNING! TERMINATION PROTOCOLS ACTIVATED! COMMENCING EMERGENCY SHUTDOWN!". If the switch is activated again, then the "All Systems Normal" message will appear again, and the LED will turn on as well. One final precaution made to this fail-safe system is that, in case the transmission between the transmitter and the receiver is lost, the emergency system shutdown procedure will be activated. To test this, disconnect the transmitter from your computer. This is simulating that either the transmitter is too far away to receive a signal, or that the transmitter has been damaged/destroyed. Once the transmitter has been disconnected, the LED will turn off, and a new message will be displayed on the screen, declaring "WARNING! LOST CONNECTION WITH TRANSMITTER! COMMENCING EMERGENCY SHUTDOWN!". Once you reconnect the transmitter to the computer (or to the 9V battery with adapter), the message will change to the normal status message.  
  
##### Difference from Initial Code and Final Code  
   When creating the code for this project, I found a website that help guide me through the process of creating a transmitter/receiver using Arduino Unos (see link below). Even though the website did prove useful, I had to make major enhancements to accomplish my project's criteria. The initial code had the transmitter transmit a signal only when the button/switch had been activated. Otherwise, the transmitter would send no command. The receiver would turn on the LED if the button/switch was activated, and indicate "No radio available" if it wasn't. Although it seemed that 2/3 of what I had wanted for my project appeared to be given, it couldn't work as a fail-safe system. The initial code failed to mention how to make sure that the transmitter was still detected by the receiver. In order to do that, I had to add a new signal to the transmitter. Now for the fail-safe system to be activated and remain active, I implemented a boolean value that changed whenever the button/switch of the transmitter was activated. Now the transmitter would always be transmitting a signal to the receiver. As for the receiver code, I had to create new conditions to detect 3 signals: "activate emergency protocol", "deactivate emergency protocol/resume proper protocol", and "no signal detected". The "no signal detected" condition was already given to me. Although the code already gave me one condition, I had to add another condition. Once all of that was completed, I had to add delays to the transmitter code, and then experiment with the values of the delay values, so that the signal wasn't changing as the switch was activated. Finally, after countless experiments, I had created a system that maintained a steady signal, while being able to change signals, and presenting the proper message for them.  
  
   Thank you for trying out this program. If there are any issues/concerns, please contact me, and I will respond as quickly as I can. Have fun using/enhancing this code!  
  
   Special thanks to Mr. Peterson of Miami University, for assisting me with acquiring the capacitors I needed to complete this project, to Dr. Rajasekhar of Miami University for guiding me and helping me come up with this project, and to [www.instructables.com](http://www.instructables.com/id/Wireless-Remote-Using-24-Ghz-NRF24L01-Simple-Tutor/) for helping me set-up my circuits, and guiding me through the basic coding process to create the final product.
