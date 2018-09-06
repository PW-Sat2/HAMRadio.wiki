![description of architecture](https://user-images.githubusercontent.com/6267528/44876838-6ee54a00-aca2-11e8-89e9-c4a3b97901cd.png)

Modules highlighted in green are parts of PW-Sat2 Ground Station Desktop Application whereas block highlighted in blue is our cloud service.

1. [[Signal source|Signal-source]] - provides controls for tuning parameters of SDR/IQ recording/line in, acquires signal from selected source and sends it via ZMQ protocol
2. I/Q data via ZeroMQ connection - [[see details|Data-protocols-parameters#iq-data-via-zeromq-connection]]
3. [[Demodulator/frame decoder|Demodulator-decoder]] - gets I/Q data from signal source, performs filtering, demodulation, deframing and sends valid PW-Sat2 raw frames via ZMQ protocol.
4. Raw frames transferred via ZMQ protocol - [[see details|Data-protocols-parameters#raw-frames-transferred-via-zmq-protocol]]
5. [[Frame receiver|Received-frames-list-and-".frames"-files]] and [[cloud uploader|Cloud-uploader]] - receives frames from demodulator, saves to `.frames` file and uploads frames to our cloud-based service.
6. data send via POST requests in json format - [[see details|Data-protocols-parameters#data-send-via-post-requests-in-json-format]]
7. [[Cloud service|Cloud-uploader]] - available at [http://radio.pw-sat.pl/](radio.pw-sat.pl) - collects frames from radio amateurs and PW-Sat2 Team. It also allows for parsing of [[telemetry frames|Downlink-messages]], exploring data on charts etc.