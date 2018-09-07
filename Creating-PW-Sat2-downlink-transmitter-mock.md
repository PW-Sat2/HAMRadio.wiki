You can use [[I/Q recordings|PW-Sat2-Downlink-IQ-Signal-Recording]] of PW-Sat2 downlink signal and tx-capable SDR to create mock of our satellite.

## Mock with Pluto SDR
We've prepared GNU Radio Companion flow graph for [Pluto SDR](https://wiki.analog.com/university/tools/pluto). GRC project file you can find in [our repository](https://github.com/PW-Sat2/GSControl/blob/master/gnuradio/tools/iq_to_pluto.grc).

![image](https://user-images.githubusercontent.com/6267528/44993943-c3d3d980-af9c-11e8-8dac-4bbd46a47a03.png)

Connect Pluto SDR, launch GRC project, set path in `File Source` block and run it. Done! Now your ground station should receive PW-Sat2's beacon messages with telemetry.