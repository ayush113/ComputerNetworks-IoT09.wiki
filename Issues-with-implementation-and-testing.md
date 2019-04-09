We are currently facing the following issues during implementation and testing <br>

1. Memory error in implementation in CoAP
2. Testing with CoCoA code structure - In dumbbell topology, packets are not being sent to some clients at all
3. Testing with a simple topology does not have CON packets
4. RTO values obtained are always linearly increasing because RTT is always linearly increasing and RTT
5. RTO mainly follows the second condition where it is set to RTT<sub>sample + 2 ticks.