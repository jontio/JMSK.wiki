#Transmission settings


[Back to Manual content](Manual latest)

Transmission settings can be found by going to `tools -> Settings -> transmission`

![](http://jontio.github.io/JMSK/settings-transmission.png)

##RF

This is the the center frequency that JMSK will transmit at, be it through the soundcard or externally to the JDDS device.

##Serial

This selects both the serial port to use and whether or not the soundcard should be used or the external JDDS device. If serial is set to "PTT" the soundcard will be used, if serial is set to "JDDS" then the external JDDS device will be used. If using an external JDDS device the serial com port should be the port that the JDDS device is connected to. If using the soundcard, the serial com port can be "None" whereby JMSK will not open any com port, else JMSK will control both the RTS ( *request to send* ) and DTR ( *data terminal ready* ) pins of the serial port so is to allow connection to an external transmitter to control when the transmitter transmits. JMSK sets both RTS and DTR high to signify that the transmitter should be turned on.

##Ambles

The preamble ("pre") consists of two sections. These sections are separated by a vertical line "|". The first section will transmit continuously until the "minimum preamble" setting has timed out. At this point the second section will transmit exactly once followed by the main content.

6 special characters can be used and are inputted as follows.

* \n new line
* \a large dot
* \s sync
* \0 null
* \1 form feed
* \r randomly selected sync or null

\s \0 \1 and \r are not printable in JMSK's RX window and can be used for synchronization purposes.

The postamble ("post") is transmitted after the main content has been transmitted and just before the modulator stops. The exception to this is if the user manually aborts a transmission.

##Beaconing

If beaconing is enabled then "idle time" is the time between transmissions. JMSK will randomly select a time between the two given idle time values and will attempt to transmit at this time. If a signal is already detected, beaconing will back off and choose another random time to transmit.




[Back to Manual content](Manual latest)