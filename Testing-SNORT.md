Snort was chosen for testing because it is a very common system. To avoid having to create all the rules manually in the NFV-IDS, we used the freely available community option with a generic rule to allow testing.
The rule used in the experiment was: alert icmp any any - > any any (msg >"Ping test..."; sid:1000004;). It reads
This rule allowed monitoring of the ICMP protocol used for communication testing, either for input or output of information.

https://www.imperva.com/learn/ddos/low-orbit-ion-cannon/


![image](https://user-images.githubusercontent.com/89145934/198643772-a61bf766-5f9f-4dae-b801-1f88a5a84f47.png)



Diversos experiments foram necessários, no link abaixo tem prints e regras durante a execução dos experimento.

https://drive.google.com/drive/folders/1kRms-cvVv8vxjDL3ZAtFiIVwWwoEcq1l?usp=sharing
