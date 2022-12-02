The purpose of these experiments was to determine the difficulties and issues associated with operating NFV-IDS in a containerized environment to guide the course of the other tests. In this scenario, a wireless network connection was used and a local area network was implemented, as shown in Figure \ref{PrimeiroTeste}. The right side of the figure shows the hardware, the Linux operating system running Docker, and the container running SNORT. The left side of the figure shows the text unit{hardware} and the operating system used to execute the attacks.

![github2](https://user-images.githubusercontent.com/89145934/205204568-63c1535f-30b4-481e-8216-742619b87f75.jpg)

Snort was chosen for testing because it is a widely used intrusion detection system. To avoid having to manually create all the rules in the NFV-IDS, the freely available community option with a generic rule was used to enable the testing. The snort rules provided by the community. %No specific ports were analyzed at this time. [https://www.snort.org/faq/what-are-community-rules](https://www.snort.org/faq/what-are-community-rules)The rule used in the experiment was: \textbf{alert icmp any any - > any any (msg >''Ping test...''; sid:1000004;)}. This rule allowed monitoring the ICMP protocol used for communication tests, either for input or output of information.

To simulate the network attacker in these experiments, the Kali Linux 2020.1 operating system was installed in a VMware virtual machine to simulate full hardware. The DDoS attack was performed with the user root and the tool Hping3, which allows you to send packets of different sizes. Table below shows the Hping3 commands and their respective functions.


![github3](https://user-images.githubusercontent.com/89145934/205205068-46896437-2723-48ea-95e8-b958331a79ec.jpg)


Since it is a native Kali Linux tool and has been used in other work to perform attacker function, Hping3 facilitated the initial experiments and as the research progressed the need to use more current tools such as LOIC and HOIC was reviewed.

