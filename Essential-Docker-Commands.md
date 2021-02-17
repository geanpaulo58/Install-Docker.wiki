<pre>
docker system info
</pre>

<pre>
docker container ls
docker image ls
docker network ls
</pre>

<pre>
docker search debian
</pre>

<pre>
docker image pull debian
docker image ls
</pre>

<pre>
docker container run -dit --name servidor-debian --hostname \
servidor-debian debian
docker container ls
</pre>

<pre>
docker container attach servidor-debian
</pre>

<pre>
docker logs servidor-debian
</pre>

<pre>
docker container rm -f $(docker ps -qa)
docker container ls -a
</pre>

* **docker info ou docker system info**: Exibe informações do Docker como versão, quantidade de containers em execução, storage drivers, entre outros;
* **docker ps ou docker container ls**: Lista containers em execução;
* **docker images ou docker image ls**: Lista imagens do Docker armazenadas localmente;
* **docker network ls**: Lista redes criadas para uso do Docker;
* **docker search**: Pesquisa uma imagem no Docker HUB;
* **docker pull ou docker image pull**: Baixa do Docker Hub uma imagem do Docker, para a máquina local;
* **docker run -dit ou docker container run -dit**: Executa um container;
* **docker attach ou docker container attach**: Anexa um terminal a um container em execução;
* **--dit**: Roda o container em background, modo interativo e alocado a um TTY;
* **--name**: Define o nome do container;
* **--hostname**: Define o nome de máquina do container;
* **--restart**: Define se o container será executado, quando a máquina hospedeira for iniciada;
* **--privileged**: Concede privilégios estendidos ao container. Um exemplo de privilégios é poder gerenciar serviços, através da ferramenta systemctl;
* **docker logs**: Exibe logs de um container em execução;
* **docker rm**: Remove um container em execução;
* **docker stop ou docker container stop**: Para a execução de um container;
* **docker start ou docker container start**: Inicia a execução de um container;
* **docker rename ou docker container rename**: Renomeia um container.

