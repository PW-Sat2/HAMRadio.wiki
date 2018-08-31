![description of architecture](https://user-images.githubusercontent.com/6267528/44876838-6ee54a00-aca2-11e8-89e9-c4a3b97901cd.png)

Modules highlighted in green are parts of PW-Sat2 Ground Station Desktop Software whereas block highlighted in blue is our cloud service.

1. Signal source - provides controls for tuning parameters of SDR/IQ recording/line in, acquires signal from selected source and sends it via ZMQ protocol
2. I/Q data via ZeroMQ connection - see detailed settings
3. Demodulator/frame decoder - gets I/Q data from signal source, performs filtering, demodulation, deframing and sends valid PW-Sat2 raw frames via ZMQ protocol. It also saves received frames to 
4. raw frames 
5. 
6. 
7. 