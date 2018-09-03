## I/Q data via ZeroMQ connection

```
Protocol: ZeroMQ
Address:Port: tcp://*:20001
Data type: Complex
Sample rate: 192 ksps
```

![interfaces zmq iq](https://user-images.githubusercontent.com/6267528/44945515-8bd96480-adeb-11e8-89d8-89131ed61f96.png)


## Raw frames transferred via ZMQ protocol
Contents of raw frames from demodulator is highlighted in yellow:
![image](https://user-images.githubusercontent.com/6267528/44945786-0310f780-adf0-11e8-8409-f237b573a60b.png)   

Raw frames are sent by ZeroMQ protocol via dedicated out-of-tree GRC block:   
![image](https://user-images.githubusercontent.com/6267528/44945687-06f04a00-adef-11e8-89e6-9f74d315f169.png)   
The block is available in [our repository](https://github.com/PW-Sat2/gr-kiss).   

Raw frames are received in [[Received frames list|Received-frames-list-and-".frames"-files]]. Python library used to receive data is [available in our repository](https://github.com/PW-Sat2/HAM-desktop-application/blob/main-app/libs/receiver.py)

## Data send via POST requests in json format