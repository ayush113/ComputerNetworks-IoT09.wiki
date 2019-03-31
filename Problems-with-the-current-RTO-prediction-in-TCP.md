# Problems with the current RTO prediction in TCP

Eifel Retransmission timer was proposed to handle the problems related to conventional TCP RTO calculations. Four major problems were identified with the conventional TCP RTO calculations. The first, third and fourth problem make the timer conservative whereas the second problem makes the timer aggressive. The problems with the existing TCP RTO calculations has been briefly described below.<br/>

<b>1. Prediction Flaw when the RTT drops</b><br>
The usage of the absolute value of DELTA in the RTTVAR calculations causes an undesirable behaviour in the RTO predictor. The RTO predictor goes up although the signal goes down.  When DELTA becomes negative, the connection's RTT drops to the extent that it falls below SRTT but the RTO predictor causes the RTO to rise as if the RTT has increased by the same amount. This leads to an RTO that largely over predicts the RTT, and it takes some time until the RTO has decayed to a reasonable level. 