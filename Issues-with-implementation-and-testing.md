We are currently facing the following issues during implementation and testing <br>

1. Memory error in implementation in CoAP
2. Testing with CoCoA code structure - In dumbbell topology, packets are not being sent to some clients at all
3. Testing with a simple topology does not have CON packets
4. RTO values obtained are always linearly increasing because RTT is always linearly increasing and RTT
5. The above issue is due to mishandling of negative values in CoAP. So we looked at results of authors of Eifel Retransmission timer and realised they have scaled their values. 