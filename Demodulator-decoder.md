## About

Demodulator receives I/Q data from [[signal source|Signal-source]], performs among others demodulation and deframing, finally sends correct PW-Sat2 frames to [[main application with frames list|Received-frames-list-and-".frames"-files]].   
   
It can be run from main application window:   
   
![image](https://user-images.githubusercontent.com/6267528/44960762-7c4e3e80-af05-11e8-961b-123c2c4edfe3.png)


## Settings

* If you have [[signal source|Signal-source]] running you should see moving waterfall. **Satellite signal center frequency should be at center frequency of the waterfall.** If it's not so, trim frequency in your signal source.

* **Choose proper symbol rate**. Default symbol rate is 1200 Bd, however it can be changed by the PW-Sat2 Operation Team on demand by a telecommand. Lear more [[how to determine current symbol rate|Current-symbol-rate]].

![image](https://user-images.githubusercontent.com/6267528/44960730-e0243780-af04-11e8-8641-7d9f1f82f817.png)
