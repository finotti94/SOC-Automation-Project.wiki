## Especificações da VM
> Imagem do SO: [Ubuntu 22.04 LTS](https://ubuntu.com/download/desktop)  
> RAM: 8GB (Recomendado 16 GB)  
> HDD: 50GB  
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