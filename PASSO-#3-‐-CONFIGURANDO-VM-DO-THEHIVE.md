## Especificações da VM
> Imagem do SO: [Ubuntu 22.04 LTS](https://ubuntu.com/download/desktop)  
> RAM: 8GB (Recomendado 16 GB)  
> HDD: 50GB  
> CPU: 1  
> Login: thehive  
> Senha: thehive

## Procedimentos de Pré-configuração

Para configurarmos o TheHive, será necessário instalar alguns componentes: Java, Cassandra, Elasticsearch e o TheHive. Recomendo que insira os comandos um por um para evitar qualquer tipo de problema. Com uma máquina virtual limpa, abrimos o terminal e já logo inserimos os comandos:  

`sudo su`  
`cd /root`  
`apt-get update && apt-get upgrade -y`

### Dependências 

`apt install wget gnupg apt-transport-https git ca-certificates ca-certificates-java curl  software-properties-common python3-pip lsb-release`

### Java  
Digite os seguintes comandos:  

`wget -qO- https://apt.corretto.aws/corretto.key | sudo gpg --dearmor  -o /usr/share/keyrings/corretto.gpg`  
`echo "deb [signed-by=/usr/share/keyrings/corretto.gpg] https://apt.corretto.aws stable main" |  sudo tee -a /etc/apt/sources.list.d/corretto.sources.list`  
`sudo apt update`  
`sudo apt install java-common java-11-amazon-corretto-jdk`  
`echo JAVA_HOME="/usr/lib/jvm/java-11-amazon-corretto" | sudo tee -a /etc/environment `  
`export JAVA_HOME="/usr/lib/jvm/java-11-amazon-corretto"`  

### Cassandra  

Digite os seguintes comandos:  

`wget -qO -  https://downloads.apache.org/cassandra/KEYS | sudo gpg --dearmor  -o /usr/share/keyrings/cassandra-archive.gpg`  
`echo "deb [signed-by=/usr/share/keyrings/cassandra-archive.gpg] https://debian.cassandra.apache.org 40x main" |  sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list`  
`sudo apt update`  
`sudo apt install cassandra`  

### Elasticsearch  

Digite os seguintes comandos:  

`wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch |  sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg`  
`sudo apt-get install apt-transport-https`  
`echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/7.x/apt stable main" |  sudo tee /etc/apt/sources.list.d/elastic-7.x.list`  
`sudo apt update`  
`sudo apt install elasticsearch`  

### TheHive  

Digite os seguintes comandos:  

`wget -O- https://archives.strangebee.com/keys/strangebee.gpg | sudo gpg --dearmor -o /usr/share/keyrings/strangebee-archive-keyring.gpg`  
`echo 'deb [signed-by=/usr/share/keyrings/strangebee-archive-keyring.gpg] https://deb.strangebee.com thehive-5.2 main' | sudo tee -a /etc/apt/sources.list.d/strangebee.list`  
`sudo apt-get update`  
`sudo apt-get install -y thehive`  

## Procedimentos de Configuração  

### Cassandra  

Seguindo pelo terminal, agora vamos começar configurando o Cassandra:

`nano /etc/cassandra/cassandra.yaml `  

Tirar do comentário as linhas _cluster.name_ (adicionar um nome de sua escolha, neste caso **thehive_1**) e _node.name_:

![cassandra_1](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/4c98d5a9-ef7e-4dc4-b5a4-7e6cea1f40e1)  

**Use Ctrl+W para procurar palavras-chave mais rápido.**  

Na opção _listen_address_, deverá ser colocado o IP da máquina (neste caso, **192.168.0.87**).  

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/579883b0-221d-4a46-ae5d-6a64a557e618)

Na opção _rpc_address_, deverá ser colocado também o IP da máquina (neste caso, 192.168.0.87).  

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/aeb7e088-1f60-43e5-9ba7-cc06c9466ad3)

Na opção _seeds_, deverá ser substituído o _127.0.0.1:7000_ pelo IP da máquina (neste caso, 192.168.0.87) com a porta 7000.

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/4043571b-a3b8-40fd-8fd3-b1f090c7dd8b)

Feche o arquivo usando Ctrl+X, e depois pressionando Y.  

Após configurar o Cassandra, devemos interromper o serviço e apagar os arquivos antigos do Cassandra:  

`sytemctl stop cassandra.service`  
`rm -rf /var/lib/cassandra/*`  
`sytemctl start cassandra.service`  

Para checar se o serviço está ativo, utilize o comando `sytemctl status cassandra.service`. Ele deve apresentar esta tela:  

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/d7237103-71f5-42f3-aa68-96a1acace55f)

### Elasticsearch

Seguindo pelo terminal, agora vamos começar configurando o Elasticsearch:

`nano /etc/elasticsearch/elasticsearch.yml `  

Tirar do comentário as linhas _cluster.name_ (adicionar um nome de sua escolha) e _node.name_:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/bc208610-abbb-4f53-90b6-991070de6925)

Mais abaixo, tirar do comentário a linha network.host (colocar o IP da máquina (neste caso 192.168.0.88)) e também a linha _http.port_:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/cc75d918-6bb1-4530-8f97-beff800b8a1c)

Por último, tirar o comentário da linha _cluster.initial_master_nodes_ e deixar apenas o _node-1_:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/4a7805dd-7ae1-4e36-b23e-d980fb96d334)

Feche o arquivo usando Ctrl+X, e depois pressionando Y.

Após configurar o Elasticsearch, devemos iniciar o serviço:  

`sytemctl start elasticsearch`  
`sytemctl enable elasticsearch`  

Para checar se o serviço está ativo, utilize o comando `sytemctl status elasticsearch`. Ele deve apresentar esta tela:  

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/ad3b1168-a0c9-451f-8dd6-a0a1cbabd38d)

Com os dois serviços ativos e rodando, agora iremos para a configuração do TheHive.  

### TheHive  

Antes de começarmos a configuração, precisamos checar se o usuário e grupo do TheHive possuem acesso ao caminho. Na imagem, o root é quem possui o acesso ao diretório do TheHive, e será necessário alterar isso.  

`ls -la /opt/thp`

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/d1737d97-eb13-482f-bcb2-847178a3e698)

Entramos com o comando `chown -R thehive:thehive /opt/thp` e checamos novamente com `ls -la /opt/thp`. Ele deve apresentar a seguinte tela:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/dfed7753-9fc0-4990-9930-579755770e49)

Agora podemos começar a configurar o TheHive:  

`nano /etc/thehive/application.conf`

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/03a7be99-410a-4c89-b055-ce77aa5bafb4)

Temos que substituir as seguintes informações:  

Nos dois _hostname_ substituímos pelo IP da máquina (**192.168.0.88**) e o _cluster-name_ para o mesmo configurado no Cassandra (**thehive_1** no caso):

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/004e829e-67d4-42fc-99da-b3dc422a0b6d)

Por último, na linha do _application.baseUrl_, devemos inserir o IP da máquina (ficará **"ht<span>tps://192.168.0.88:9000"**):

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/0d6364e7-b2dd-42c4-b689-54a593d73481)

Feche o arquivo usando Ctrl+X, e depois pressionando Y.  

Hora de ativar o TheHive! Entre com os comandos:  

`sytemctl start thehive`  
`sytemctl enable thehive` 

Para checar se o serviço está ativo, utilize o comando `sytemctl status thehive`. Ele deve apresentar esta tela:  

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/fae12ee0-4656-47b3-814f-17ea13b47b0a)

Por fim, testar na sua máquina host se o dashboard do TheHive está acessível (http://192.168.0.88:9000) e testar o login e senha padrão:  

![THEHIVE](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/3ab2bf76-3319-4121-8ff1-288a2b552a68)

**Login: admin<span>@thehive.local**  
**Senha: secret**

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/16ab2507-33e9-4160-b933-5f619de02797)

