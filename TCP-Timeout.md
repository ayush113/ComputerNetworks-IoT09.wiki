# Overview of TCP timeout calculations

1. EstimetedRTT = 7/8 * EstimatedRTT + 1/8 * SampleRTT
2. DevRTT = 3/4 * DevRTT + 1/4 * abs(SampleRTT - EstimatedRTT)
3. Timeout = EstimatedRTT + 4 8 DevRTT
4. RTO = MAX(Timeout , 2 * ticks)

EstimatedRTT is the predicted value of RTT.
DevRTT is the deviation of RTT from the estimated value.
Timeout is the prediction of upper limit of the RTT.
ticks indicates the granularity of timers in OS.

Problem : To predict an appropriate value of RTO which does not time out prematurely leading to spurious re-transmissions. Also the RTT should not be too high as to cause long delays in communication.
 