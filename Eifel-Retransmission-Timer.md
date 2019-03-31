# Overview of Eifel Retransmission Timer

Eifel Retransmission timer was proposed to handle the problems related to conventional TCP RTO calculations. Four major problems were identified with the conventional TCP RTO calculations. The first, third and fourth problem make the timer conservative whereas the second problem makes the timer aggressive. The problems with the existing TCP RTO calculations has been briefly described below.<br/>

It was proposed because of the following problems with the normal timer:<br/>
1. Prediction Flaw when the RTT drops
2. Failure of the magic numbers(The Knobs in TCP RTT Calculation)
3. The REXMT-Restart Bug
4. Timer Granularity
<br/>
The following set of calculations is used for RTO calculation:  

![Eifel Retransmission Timer ](https://i.imgur.com/WObFdkm.png)

