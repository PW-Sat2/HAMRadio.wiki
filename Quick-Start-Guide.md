## Disclaimer
> **Quick Start Guide** describes in general a path that one has to go through to contribute to the PW-Sat2 project (i.e receive signal and upload decoded frames to cloud service). For more details follow links in the Quick Start Guide or find detailed descriptions and instructions in [[Receiving Guide | Receiving-Guide]].

## Quick Start Guide

1. Create an account ([sign up](http://radio.pw-sat.pl/signUp)) and then ([sign in](http://radio.pw-sat.pl/signIn)) on our service dedicated for radio amateurs.
2. [Download PW-Sat2 Ground Station Desktop Application](http://radio.pw-sat.pl/communication/desktopsoftware) for your platform and [[install/run|Installation-guide]] it.
3. [Download credentials](http://radio.pw-sat.pl/communication/yourcredentials) for your account and load them in the desktop application ([[Account section|Credentials-loading]]).
4. Make sure that you have installed all needed drivers for your SDR receiver if needed (e.g. Funcube Pro+ should work out of the box, see details in next step). 
5. Take care of [[Doppler shift compensation|Doppler-shift-compensation]].
6. **[[Run selected Signal source|Signal-source]]** in Ground Station Application. Keep signal source window open so it can deliver I/Q data to demodulator. Go to next step.

7. **[[Run Demodulator|Demodulator-decoder]]** - choose symbol rate (see [[how to determine current symbol rate|Current-symbol-rate]]). Keep demodulator window open so it can decode I/Q data and deliver decoded frames to main window. Go to next step.

8. Decoded frames should appear in [[frames list|Received-frames-list-and-".frames"-files]] in main window.
9. By default received frames will be uploaded to [[cloud|Cloud-uploader]]. Each uploaded frame has its own UUID - click a link to view frame in the cloud. Telemetry frames are automatically decoded on server (cloud) side.  
![image](https://user-images.githubusercontent.com/6267528/44866024-48b0b180-ac84-11e8-90b2-86f6b3cd47ff.png)

### Video Guides

[Available soon]
 
### Troubleshooting

1. Check logs in `logs` directory
2. Run application in terminal to see debug output
3. Try to run application with super-user privileges (for instance if it's needed to access SDR resources)
4. Look for similar problems and solutions in [issues](https://github.com/PW-Sat2/HAMRadio/issues) or [add an issue](https://github.com/PW-Sat2/HAMRadio/issues/new) in this repository.

Check [[troubleshooting page | Troubleshooting]].


### Application screenshots
![image](https://user-images.githubusercontent.com/6267528/44865679-439f3280-ac83-11e8-9b99-7dc28577a1de.png)

![image](https://user-images.githubusercontent.com/6267528/44866629-11db9b00-ac86-11e8-960f-dcaca68f5e16.png)


