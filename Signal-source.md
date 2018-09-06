## About
Signal source module aims to deliver I/Q data for demodulator. There are numerous supported signal sources. For each type of the source there are provided controls for parameters tuning.

## Available sources

### Linux

* **Recorded I/Q files** - you can choose a file with recorded signal - check [[I/Q files format|I-Q-files-format]]. If center frequency of the I/Q file is not the PW-Sat2 center frequency, there is a frequency offset field (in Hz) where you can specify the actual offset:
![image](https://user-images.githubusercontent.com/6267528/44956711-bc430080-aec8-11e8-8ddc-ef9b6ff46c6d.png)

* **Funcube Dongle Pro+** - on Arch you have to [[run the app with sudo|Troubleshooting#funcube-dongle-pro-source-is-not-launching-on-arch]].
* **[[RTL-SDR|RTL-SDR]]** - to use RTL-SDR with PW-Sat2 application it must be [[accessible from normal user|Troubleshooting#rtl-sdr-source-is-not-launching]].

* **Pluto SDR** - make sure that operating system has connected to Pluto's network adapter (especially on Debian).
* **[[Audio in (SSB - USB)|Audio-in-(SSB---USB)]]**
   
### Windows

* **Recorded I/Q files**
* **RTL-SDR** - follow [RTL-SDR QSG](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/) to install drivers
* **[[Audio in (SSB - USB)|Audio-in-(SSB---USB)]]**


## Running
In main window go to tab "Signal source", choose proper source and click "Run source". It might take a while to show window with a signal source.

![image](https://user-images.githubusercontent.com/6267528/44937758-2483cc00-ad7b-11e8-9c3e-94f869164d18.png)

## Software Defined Radio sources

There are separate settings for SDR center frequency and PW-Sat2 frequency to get rid of [DC spike](https://ukhas.org.uk/_media/guides:sdr3.png). Since rest of the software (i.e. [[Demodulator|Demodulator-decoder]]) expects PW-Sat2 signal at center frequency, [Frequency Xlating FIR Filter](http://blog.sdr.hu/grblocks/xlating-fir.html) GRC block is used in order to get rid of introduced offset.

![image](https://user-images.githubusercontent.com/6267528/45085423-f39bf200-b100-11e8-8afc-54ea7011d2ea.png)

**① SDR Center Frequency (Hz)** - set it lower or higher than PW-Sat2 Frequency   
    
**② PW-Sat2 Frequency (Hz)** - set it to [[PW-Sat2 downlink frequency|Downlink-parameters]]   
    
**③ Doppler correction (Hz)** - see [[Doppler shift compensation|Doppler-shift-compensation]]   
    
**④ Center PW-Sat2 Frequency (with Doppler correction) (Hz)** - it's ② + ③   
   
**⑤ Center frequency on waterfall is "Current PW-Sat2 Frequency (with Doppler correction)"** - "zero" frequency on waterfall is ② + ③   
   
   
Satellite signal's center frequency should be at center frequency of waterfall in signal source, like in this image:   
    
![image](https://user-images.githubusercontent.com/6267528/45086320-247d2680-b103-11e8-99c3-6d5de60d63ab.png)


## SSB signal source

Audio in signal source takes upper sideband demodulated signal from system audio recording device. This option is suitable for analog radio receivers with SSB-USB demodulator connected to PC via audio line in. See [[Audio in (SSB USB)|Audio-in-(SSB---USB)]] for more details.


## Backup I/Q data

All signal sources (but IQ File Source) save IQ data to `iq_data_from_current_session` file. Saved I/Q data are after frequency correction (zero-frequency is PW-Sat2 frequency). The file is **overwritten** each time a signal source is launched. ([[IQ files spec|I-Q-files-format]])

## Troubleshooting 

If signal source cannot be launched, the reason can be found thanks to debug output. Launch the application in terminal:

```
cd pw-sat2-gs
./PW-Sat2_Ground_Station
```
and click 'Run source' to see error message/exception.


## Technical details

All signal sources are generated from GnuRadio Companion flow graphs, freezed by Pyinstaller and run from the main app.
GnuRadio Companion flow graphs for all signal sources are [available in our repository](https://github.com/PW-Sat2/GSControl/tree/master/gnuradio/downlink/source).