## Especificações da VM
> Imagem do SO: [Ubuntu 22.04 LTS](https://ubuntu.com/download/desktop)  
> RAM: 8GB (Recomendado 16 GB)  
> HDD: 50GB  
> CPU: 2  
> Login: wazuh  
> Senha: wazuh  

## Procedimentos de Configuração

1. Abra o Terminal e entre com os seguintes comandos:  

`sudo su`  
`cd /root`  
`apt-get update && apt-get upgrade -y`  

![wazuh_1](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/54feecfe-e9c9-44c1-97a1-559d3585d824)

2. Instalando o Wazuh na máquina (seguindo a [documentação](https://documentation.wazuh.com/current/quickstart.html)):

`curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh && sudo bash ./wazuh-install.sh -a` 
 
Caso o comando não funcione, será necessário instalar o comando _curl_: `sudo apt install curl`, e depois para verificar se foi instalado e a versão: `curl --version`  

Após a instalação do Wazuh, é importante guardar as informações de user e password:

![wazuh_2](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/312b7a42-0ddc-4fc6-906f-5dc5a24d8c95)

user: admin  
password: tiT+8r*Xi1W97zH8NH34uqpIuw?oMni7  

Use o comando `ip address` para saber o IP da máquina onde o Wazuh está instalado. Neste caso, o número IP é o **192.168.0.86**.

Na sua máquina host, abra o browser e insira o endereço **https://192.168.0.86**.

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/f9813142-4ab2-4e16-8f77-b7fef1715560)
