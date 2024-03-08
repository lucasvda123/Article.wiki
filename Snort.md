Como instalar o SNORT usando Docker de forma simples.  

Opção Snort3

Este é um contêiner versão do Snort3, exemplo usando exemplo da cisco 

Baixe o contêiner
$ docker pull ciscotalos/snort3

Iniciar o contêiner
$ docker run --name snort3 -h snort3 -u snorty -w /home/snorty -d -it ciscotalos/snort3 bash

Aqui voce pode escolher iniciar com formatos 

Entrar no contêiner Snort
$ docker exec -it snort3 bash

Parar o contêiner Snort
$ docker kill snort3

Lembrando aqui é apenas exemplo para instalação. 

