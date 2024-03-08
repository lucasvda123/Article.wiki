Crie uma imagem personalizada do Nginx: 
Você pode criar uma imagem personalizada do Nginx usando um arquivo de configuração Dockerfile. 

Esse arquivo especificará as dependências, configurações e comandos necessários para construir a imagem. Por exemplo:

FROM nginx:latest 
COPY nginx.conf /etc/nginx/nginx.conf 
Configure o arquivo nginx.conf: 

No diretório onde você está criando o arquivo Dockerfile, é necessário criar o arquivo nginx.conf e configurá-lo para funcionar corretamente com sua aplicação.

events { 
    web 1024;
} 
http { 

   upstream site {
     server http://127.0.0.1:4200 weigth=3;
     server http://127.0.0.1:4201 weigth=3;
   }

   server {  
      listen 80; 
      server_name meusite.com;
      location / { 
           proxy_pass site; 
           proxy_http_version 1.1;  
      } 
   }
  } 


No exemplo acima, estamos configurando o servidor Nginx para ouvir na porta 80 e encaminhar todas as solicitações para a aplicação hospedada em [http://127.0.0.1:4200](http://127.0.0.1:4200./)[.](http://127.0.0.1:4200./)


O web  1024 significa que cada worker vai poder ter 1024 conexões simultâneas

Construa a imagem: 

No diretório onde você criou o Dockerfile, execute o seguinte comando para construir a imagem:
docker build -t seu-nginx

Execute o contêiner: 

Agora que a imagem foi construída, você pode executar o contêiner do Nginx com o seguinte comando:
docker run -d -p 80:80 seu-nginx

Isso iniciará um contêiner do Nginx e o vinculará à porta 80 do seu sistema host.

A partir daqui, você poderá acessar sua aplicação, hospedada em http://127.0.0.1:4200/ e [http://127.0.0.1:420](http://127.0.0.1:4200/)1 , por meio do servidor Nginx configurado adequadamente.