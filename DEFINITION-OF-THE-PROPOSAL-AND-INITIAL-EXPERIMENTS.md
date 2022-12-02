The default model NFV-IDS in this master thesis is based on NFVs implemented in Docker containers. This model is first compared to the traditional VM-based IDS model, considering the following metrics in terms of compute resource consumption: Processing, Memory, Network Bandwidth and Data Storage. By analyzing the measures taken, we try to verify the efficiency of the consumption of computational resources and highlight the characteristics of the proposed virtualization model that have an impact on these metrics, thus seeking their benefits and satisfaction and guiding the final experiments of this work. In addition to the analysis of the consumption of computational resources, the scalability of the network function is also observed.

To analyze the performance of the NFV-based IDS network function, containers in Docker were used to implement two preliminary test scenarios: a local scenario\ref{cenarioLocal} and a distributed scenario\ref{cenarioDistribuido}. These experiments aimed at a prior analysis of the relevant factors to be considered in the work. The composition of the devices used for the tests is described in Table 1.

\begin{table}[!htb]
\footnotesize
\centering
\caption{Tabela de \textit{hardware}.}
\label{Tabela1}
\begin{tabular}{|p{2,2cm}|c|c|c|c|c|c}
\hline
\textbf{2021} &
  \multicolumn{1}{l|}{\textbf{Versão S.O.}} &
  \multicolumn{1}{l|}{\textbf{Processador}} &
  \multicolumn{1}{l|}{\textbf{Memória}} &
  \multicolumn{1}{l|}{\textbf{Rede}} &
  \multicolumn{1}{l|}{\textbf{Armazenamento}} \\ \hline
Servidor Docker
& Ubuntu 18.04.5 LTS  & Intel I5 8ª  & 12Gb  & Gigabit & SSD\\ \hline
Computador Atacante                                            
& Windows 10  & Intel i3 8ª  & 8Gb  & Ggabit & SSD \\ \hline
\end{tabular}\\
