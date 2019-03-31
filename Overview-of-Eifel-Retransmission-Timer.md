# Overview of Eifel Retransmission Timer
In order to tackle the problems of the existing TCP timer, the Eifel Timer was introduced. The RTO predictor is described by the following equations - <br>
![Eifel Retransmission Timer ](https://i.imgur.com/WObFdkm.png)

The Eifel Retransmission Timer handles the problems in the following manner - <br><br>
<b>1. Predicting a decreasing RTT</b><br>
We define RTTVAR to be constant when DELTA is smaller than zero. Thus the RTO decreases only as fast as the SRTT decreases. Thus RTO derived from Eifel does experience the spikes seen with TCP timer when RTT drops.<br><br>
<b>2. Scaling the Gains and the Variation Weight</b><br>
The Eifel Timer replaces the constant estimator gains described in the TCP timer with a single gain for RTTVAR and SRTT. The gain scales with sender's load which depends on RTT sampling rate. 