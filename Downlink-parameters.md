### Downlink transmitter parameters
* Transceiver model: [ISIS TRXVU Rev.B](https://www.isispace.nl/product/isis-uhf-downlink-vhf-uplink-full-duplex-transceiver/)
* Transmitter frequency: 435.275 MHz
* Total frequency error: 100 Hz
* Peak output power: 27 dBm (0.5 W)
* ITU emission class: 15K0G1DAN
* Modulation: BPSK
* Transmission bitrate: **default: 1.2 kbps**, may be higher: see [[more info|Current-symbol-rate]]
* Scrambling polynomial: x^17 + x^12 + 1 (G3RUH)
* Protocol: AX.25
* BPSK data flow:
![data-flow-comm](https://user-images.githubusercontent.com/8562400/45218750-fa656900-b2a8-11e8-9f22-a7aa4f826d04.jpg)
`Raw Data` comes from OBC, packed into frames with [custom format](https://github.com/PW-Sat2/PWSat2OBC/wiki/Frames-format).

### Downlink UHF antenna parameters
* Antenna gain: 0 dBi
* Type: dipole
* Polarization: linear
* Radiated power (EIRP): 27 dBm
* UHF antenna gain pattern:
![pwsat2_uhf-antenna-gain](https://user-images.githubusercontent.com/8562400/45218446-ebca8200-b2a7-11e8-814f-4242ee8a7006.jpg)
* Antenna placement on PW-Sat2:
![uhf-dipole](https://user-images.githubusercontent.com/8562400/45219924-bffdcb00-b2ac-11e8-9ec0-98a6d34d0f1f.png)
