#Main window


[Back to Manual content](Manual latest)

![](http://jontio.github.io/JMSK/jmsk-screenshot-win-v1.1.png)

Main window

##Data rate

Data rate controls both the modulation and demodulator.

##Locking BandWidth

locking bandwidth is the bandwidth that will be looked at for valid signals. signals outside this bandwidth cannot be acquired. This bandwidth can be smaller than the bandwidth of the signal itself.

##Squelch

Squelch prevents text appearing in the RX window until a signal is seen to be present.

##AFC

JMSK always adjusts its frequency to Acquire signals. The AFC setting however adjusts the center of the locking bandwidth to center on the acquired frequency once the signal has been acquired. If no signal has been detected for center frequency of the locking bandwidth is not moved.

##Transmit on idle

The transmit on idle setting causes the modulator to not stop transmitting once the post amble has been transmitted. To maintain synchronicity NULL and SYNC the characters are sent randomly.

##Enable Beacon

The enable beacon setting will cause a periodic beacon to happen using the settings as given in `tools -> settings -> transmission`

##TX/RX

TX/RX starts and stops the modulator manually. The demodulator runs even when the modulation is running.

##Yellow vertical line and green bar

The yellow vertical line signifies the current RX frequency. The green bar around the vertical line is the locking bandwidth. To change the RX frequency either click with the mouse to the desired frequency or click and drag the green locking bandwidth to the desired frequency.

##Freq and EbNo in status bar

"Freq" in the status bar shows the current reception frequency; this frequency will always be within the locking bandwidth.

"EbNo" is the signal strength. It is reported in energy per received bit with respect to the noise density. Theoretically even values less than 10dB are usable.

![](http://jontio.github.io/JMSK/EbNo.png)



[Back to Manual content](Manual latest)
