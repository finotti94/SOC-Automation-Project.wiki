## Especificações da VM
> Imagem do SO: [Ubuntu 22.04 LTS](https://ubuntu.com/download/desktop)  
> RAM: 8GB (Recomendado 16 GB)  
> HDD: 50GB  
> CPU: 1  
> Login: thehive  
> Senha: thehive

## Procedimentos de Pré-configuração

Para configurarmos o TheHive, será necessário instalar alguns componentes: Java, Cassandra e o Elasticsearch.

### Java  
Abra o terminal e digite os seguintes comandos:  

`sudo su`  
`cd /root`  
`apt-get update && apt-get upgrade -y`  

Estes podem ser inseridos de uma vez no terminal:

`wget -qO- https://apt.corretto.aws/corretto.key | sudo gpg --dearmor  -o /usr/share/keyrings/corretto.gpg`  
`echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" |  sudo tee -a /etc/apt/sources.list.d/corretto.sources.list`  
`sudo apt update`  
`sudo apt install java-common java-11-amazon-corretto-jdk`  
`echo JAVA_HOME="/usr/lib/jvm/java-11-amazon-corretto" | sudo tee -a /etc/environment `  
`export JAVA_HOME="/usr/lib/jvm/java-11-amazon-corretto"`

### Cassandra  

Abra o terminal e digite os seguintes comandos:  

`wget -qO -  https://downloads.apache.org/cassandra/KEYS | sudo gpg --dearmor  -o /usr/share/keyrings/cassandra-archive.gpg`  
`echo "deb [signed-by=/usr/share/keyrings/cassandra-archive.gpg] https://debian.cassandra.apache.org 40x main" |  sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list`  
`sudo apt update`  
`sudo apt install cassandra`  

### Elasticsearch  

Abra o terminal e digite os seguintes comandos:  

`wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch |  sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg`  
`sudo apt-get install apt-transport-https`  
`echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/7.x/apt stable main" |  sudo tee /etc/apt/sources.list.d/elastic-7.x.list`  
`sudo apt update`  
`sudo apt install elasticsearch`  

## Procedimentos de Configuração  

1. Seguindo pelo terminal, agora vamos começar configurando o Cassandra:

`nano /etc/cassandra/cassandra.yaml `

![cassandra_1](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/4c98d5a9-ef7e-4dc4-b5a4-7e6cea1f40e1)  

**Use Ctrl+W para procurar palavras-chave mais rápido.**  

Na opção _listen_address_, deverá ser colocado o IP da máquina (neste caso, 192.168.0.87).  

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/579883b0-221d-4a46-ae5d-6a64a557e618)

Na opção _rpc_address_, deverá ser colocado também o IP da máquina (neste caso, 192.168.0.87).  

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/aeb7e088-1f60-43e5-9ba7-cc06c9466ad3)

Na opção _seeds_, deverá ser substituído o _127.0.0.1:7000_ pelo IP da máquina (neste caso, 192.168.0.87) com a porta 7000.

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/4043571b-a3b8-40fd-8fd3-b1f090c7dd8b)

Feche o arquivo usando Ctrl+X, e depois pressionando Y.  

2. Após configurar o Cassandra, devemos interromper o serviço e apagar os arquivos antigos do Cassandra:  

`sytemctl stop cassandra.service`
`rm -rf /var/lib/cassandra/*`
`sytemctl start cassandra.service`

Para checar se o serviço está ativo, utilize o comando `sytemctl status cassandra.service`. Ele deve apresentar esta tela:  

