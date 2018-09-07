> RTL-SDR is a low cost and widely known dongle SDR. The origins of RTL-SDR stem from mass produced DVB-T tuner dongles. The cheapest versions of this SDR can be purchased for few $.

## Linux
* Should work out of the box on Linux.
* You have to add `udev rules` to make RTL-SDR [[accessible without root|Troubleshooting#rtl-sdr-source-is-not-launching]].

![screenshot from 2018-09-02 19-53-54](https://user-images.githubusercontent.com/6267528/44959132-46e82780-aeea-11e8-8fa3-ab3038cc406b.png)

* AGC is turned off.
* Sample rate of the RTL-SDR is fixed at 960 kbps, then it is decimate by a factor of 5.

### GNU Radio Companion flow graph: 
![image](https://user-images.githubusercontent.com/6267528/44983737-852d2780-af7a-11e8-9e2c-cd102562abf6.png)
