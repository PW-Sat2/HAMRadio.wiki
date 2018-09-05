SDR [[signal sources|Signal-source]] (like FCD+, RTL-SDR, etc.) have built-in functionality of Doppler shift compensation with help of [GPredict software](http://gpredict.oz9aec.net/) (available for Linux and Windows operating systems).

# Principle of operation

The idea is to capture bandwidth wide enough to cover Doppler effect shift (about +/- 15 kHz) without SDR center frequency tuning (it could lead to undesired spurious signals during the re-tuning and acquiring the PLL). Hence, mixing is done in software utilizing [Frequency Xlating FIR Filter](http://blog.sdr.hu/grblocks/xlating-fir.html).

# Configuration

1. Install [GPredict software](http://gpredict.oz9aec.net/) for your platform   
2. Go to Preferences -> Interfaces -> Radios and click "Add new" button:   

![image](https://user-images.githubusercontent.com/6267528/45089430-6a8ab800-b10c-11e8-81a1-4eba1647110b.png)

![image](https://user-images.githubusercontent.com/6267528/45089463-8ee69480-b10c-11e8-9118-fd595e515ed5.png)

3. Set `Host: localhost` and `Port: 4532` and click OK button:   

![image](https://user-images.githubusercontent.com/6267528/45089648-1b915280-b10d-11e8-84d6-e102b93322d5.png)   
    
Radio entry should be on list:   
    
![image](https://user-images.githubusercontent.com/6267528/45089746-79259f00-b10d-11e8-9678-68b820436798.png)   

Close the window clicking OK button.   
   
4. In main window launch "Radio control":   

![image](https://user-images.githubusercontent.com/6267528/45090013-55168d80-b10e-11e8-815f-cca87eebd42c.png)   

5. Configure "Radio control" window:   
   
![image](https://user-images.githubusercontent.com/6267528/45090537-e63a3400-b10f-11e8-9283-84176eb09d7f.png)   
   
**① Set PW-Sat2 frequency:** `435.275 MHz` - it must be strictly 435.275 MHz because [[signal sources|Signal-source]] works assuming this frequency in GPredict is set. Otherwise Doppler correction will be incorrect!    
   
**②** Set from dropdown list 'radio' defined in 3rd step. Make sure that you have launched signal source. Then click "Engage" button.   
   
**③** In Target section select PW-Sat2 and click "Track". (Make sure that you have loaded [[PW-Sat2 TLE|Orbit-and-Tracking-(TLE)#tle-data]])   
    
**④** Compare Doppler indication in GPredict Radio Control and Signal source window. Should be the same and update in 1 s rate.

