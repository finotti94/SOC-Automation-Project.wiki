***
## Seção Extra - Logins e Senhas

Se as credenciais forem perdidas ou você não as tiver, você pode recuperá-las tendo acesso ao arquivo que possui todas as senhas. Primeiro, acesse o terminal da máquina virtual do Wazuh Manager. Digitando o comando `ls`, a janela deve aparecer desta maneira:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/74f243f2-0401-481d-a7a6-3c1ddacab505)

Agora, extraímos os arquivos do _wazuh-install-files.tar_ usando o comando `tar -xvf wazuh-install-files.tar`:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/99f88729-ae36-4642-bfd8-9887ad267d2c)

Usando o comando `cd wazuh-install-files/`, navegamos para dentro da pasta e procuramos o arquivo _wazuh-passwords.txt_:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/3dc3847f-8c01-445e-90ec-b078b67fe957)

Usando o comando `cat wazuh-passwords.txt`, temos a lista de senhas do Wazuh. Procuramos por duas específicas, são elas a senha de admin e a do API:

![wazuh_3](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/6d0e2d12-7bd2-4423-b0eb-adb3b0968c04)

***

## Adicionando um Agente no Wazuh

1. Entrando pelo link https://192.168.0.86, acessamos o dashboard do Wazuh:  

user: admin  
password: tiT+8r*Xi1W97zH8NH34uqpIuw?oMni7

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/05076cb2-bd0f-49b1-82b1-c167764e29a0)

2. Siga a configuração abaixo, selecionando o Windows (nosso cliente), endereço do servidor do Wazuh (**192.168.0.86**), e um nome para o agente (**wazuh_agent** neste caso)

![FireShot Capture 061 - Wazuh - Wazuh - 192 168 0 86](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/f2f685c7-b7a1-40ce-8ccd-1368ab4baabc)

3. Copie o comando descrito no penúltimo passo, e na máquina virtual do cliente Windows, inicie o Windows PowerShell como administrador, cole-o e execute-o. Logo após o comando for finalizado, entre com o comando do último passo (`NET START WazuhSvc`) para iniciar o serviço:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/b2f49d7c-9bb2-4c06-bb96-b3b6d632c37d)

4. Visualizando pelos Serviços, podemos ver que o Wazuh está em execução:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/118b8a47-be01-4a59-98d3-dddce7e3639a)

5. Voltando ao Wazuh, podemos fechar a tela de configuração, e já podemos ver que um dos agentes já estará online (pode demorar um pouco para o serviço subir):

![FireShot Capture 063 - Wazuh - Wazuh - 192 168 0 87](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/f33f6f57-d58d-4a9d-9fb6-6aee22e7bd57)

![FireShot Capture 063 - Wazuh - Wazuh - 192 168 0 86](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/9f098459-2894-4719-bdd8-49adb1af37ac)