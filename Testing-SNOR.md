Snort was chosen for testing because it is a very
used. In order not to have to create all the rules manually in the NFV-IDS, we used the
freely available, community option, with a generic rule to enable testing.
The rule used in experiment was: alert icmp any any -> any any (msg>“Ping test...”; sid:1000004;). It is
This rule allowed monitoring the ICMP protocol, used for communication tests, either for
input or output of information.

https://www.imperva.com/learn/ddos/low-orbit-ion-cannon/


![image](https://user-images.githubusercontent.com/89145934/198643772-a61bf766-5f9f-4dae-b801-1f88a5a84f47.png)
