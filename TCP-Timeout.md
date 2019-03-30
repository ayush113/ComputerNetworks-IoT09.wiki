# Overview of TCP timeout calculations

1. EstimetedRTT = 7/8 * EstimatedRTT + 1/8 * SampleRTT
2. DevRTT = 3/4 * DevRTT + 1/4 * abs(SampleRTT - EstimatedRTT)
3. Timeout = EstimatedRTT + 4 * DevRTT
4. RTO = MAX(Timeout , 2 * ticks)

"EstimatedRTT" is the predicted value of RTT.<br/>
"DevRTT" is the deviation of RTT from the estimated value.<br/>
"Timeout" is the prediction of upper limit of the RTT.<br/>
"ticks" indicates the granularity of timers in OS.<br/>

### Problem : <br/>
To predict an appropriate value of RTO which does not time out prematurely leading<br/>
to spurious re-transmissions. Also the RTT should not be too high as to cause long<br/>
delays in communication. 
The issues with this timer include the magic numbers like 1/8 and 4 that don't work clearly when the sampling rate is more than 1 per RTT. To adapt to such situations the eifel retransmission timer suggests gains based on the flight of the sender's load.  
 