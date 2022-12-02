The default model NFV-IDS in this master thesis is based on NFVs implemented in Docker containers. This model is first compared to the traditional VM-based IDS model, considering the following metrics in terms of compute resource consumption: Processing, Memory, Network Bandwidth and Data Storage. By analyzing the measures taken, we try to verify the efficiency of the consumption of computational resources and highlight the characteristics of the proposed virtualization model that have an impact on these metrics, thus seeking their benefits and satisfaction and guiding the final experiments of this work. In addition to the analysis of the consumption of computational resources, the scalability of the network function is also observed.

To analyze the performance of the NFV-based IDS network function, containers in Docker were used to implement two preliminary test scenarios: a local scenario and a distributed scenario. These experiments aimed at a prior analysis of the relevant factors to be considered in the work. The composition of the devices used for the tests is described in Table 1.

![github](https://user-images.githubusercontent.com/89145934/205197320-5ba52403-2796-46ed-ab6a-2d06b0562c31.jpg)


For all developed scenarios, Docker was installed on Linux using the Ubuntu 18.04.5 LTS [https://ubuntu.com/](https://ubuntu.com/) distribution. To assist with container management and orchestration (images, network interfaces, and compute resource consumption), \textit{Portainer}[https://www.portainer.io](https://www.portainer.io) was used. To perform the initial DDoS attacks, the tool Hping3\footnote{https://tools.kali.org/information-gathering/hping3} was used, which was later replaced by the tool LOIC [https://www.imperva.com/learn/ddos/low-orbit-ion-cannon/](https://www.imperva.com/learn/ddos/low-orbit-ion-cannon/), as it provides the ability to perform HTTP-type attacks and is a tool used by several groups of cybercriminals.


