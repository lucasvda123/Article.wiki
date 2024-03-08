Requisito ter o Docker Engine
Como instalar o Docker Engine no Linux
Docker Engine também está disponível para Windows, macOS e Linux, por meio do Docker Desktop. 


- Cuidar para pegar versões do linux estável, em nossos testes foi utilizado o DEBIAN, versão estável 11.2 e 10.2

local para baixar o DEBIAN  https://www.debian.org/CD/http-ftp/

este manual abaixo é para compreender melhor como funciona o Debian

[install.pdf](https://github.com/lucasvda123/Article/files/14542342/install.pdf)


Passo 1. Abra um terminal;
Passo 2. Primeiramente, instale algumas dependências;

comandos: 

sudo apt install apt-transport-https  ca-certificates curl gnupg2 software-properties-common

Passo 3. O próximo passo é adicionar a chave GPG oficial ao repositório. Isso garante que os pacotes baixados não sejam comprometidos;

curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -

Passo 4. Usando este repositório, você pode instalar as versões de teste e nightly. No entanto, usaremos o canal estável para executar a instalação;

sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/debian/ $(lsb_release -cs) stable"

Passo 5. Agora que o repositório do Docker foi adicionado corretamente, poderemos atualizar o cache do APT.

sudo apt update

Passo 6. Agora, para instalar o Docker, use o seguinte comando;

sudo apt install docker-ce docker-ce-cli containerd.io

Passo 7. Em seguida, verifique se o serviço Docker foi iniciado corretamente com este comando;

sudo systemctl start docker

Passo 8. E se você quiser que o Docker inicie na inicialização, execute o comando abaixo;

sudo systemctl enable docker

Passo 9. Em seguida, verifique o status do serviço:

sudo systemctl status docker

Passo 10. Se o serviço Docker está funcionando corretamente, execute o docker hello-world;

sudo docker run hello-world


Pronto! Agora voce já tem o docker em operação no debian. 











