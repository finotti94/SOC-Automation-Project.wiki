## Objetivos
* Configurar corretamente o Wazuh;
* Enviar telemetria contendo Mimikatz;
* Acionar um alarme personalizado para o Mimikatz.

## Procedimentos de Configuração

Quando instalamos o Wazuh Agent na máquina virtual do Windows, o diretório de configuração ficará localizado neste lugar, sob o nome de _ossec-agent_:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/1fb55f0e-0c67-4a07-a2f7-7d448b36ae15)

O arquivo que estamos procurando é o _ossec.conf_, o qual iremos editar algumas configurações. A prior, faça uma cópia de backup do arquivo antes de editá-lo. Sendo assim, abra o arquivo com o bloco de notas executando como administrador:

![ossec](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/b06886da-3fb2-403b-918a-90b71ed9d0a2)

Abaixo de _<!-- Log analysis -->_, faremos uma cópia de parte do código para criar o canal de logs do sysmon e configurar com o nome do seu canal. O nome do canal pode ser encontrado no Visualizador de Eventos do Windows, e seguindo o caminho:

`Logs de Aplicativos e Serviços > Microsoft > Windows > Sysmon > Operational`

Clicando com o direito e selecionando Propriedades, utilizaremos o Nome Completo informado:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/a1ef408d-74c0-485f-9dea-7fa2fb083b02)

Após isso, faremos uma cópia do código, alterando o nome _Application_ para _Microsoft-Windows-Sysmon/Operational_:

```
<localfile>  
   <location>Microsoft-Windows-Sysmon/Operational</location>
   <log_format>eventchannel</log_format>
</localfile>
```

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/013be94c-b90d-4311-ac31-768110e46454)

Salve o arquivo, vá em Serviços, procure pelo Wazuh e reinicie-o:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/a6265e7e-14f3-4a13-b367-3f112d27aa5f)

NOTA: toda vez que você alterar alguma configuração, você deve reiniciar o serviço.

## Gerando Telemetria

Nosso próximo passo é baixar o [Mimikatz](https://www.sentinelone.com/cybersecurity-101/mimikatz/). Mimikatz é um aplicativo que atacantes e pentesters usam para extrair credenciais de sua máquina. Antes de fazer o download, devemos realizar algumas mudanças nas configurações de segurança da máquina:

1. Vá em **Segurança do Windows > Proteção contra vírus e ameaças > Configurações de proteção contra vírus e ameaças > Exclusões**, e em **Adicionar ou remover exclusões** adicione o caminho para a pasta de Downloads, para que o Mimikatz não seja detectado e excluído:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/81c94bbd-01dc-4e7a-b7f9-83fa41637501)

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/bfbbca9e-9b86-448c-b8f5-c5e83e0c2c33)

2. Baixe o [Mimikatz](https://github.com/gentilkiwi/mimikatz/releases/tag/2.2.0-20220919). Pode ser que, dependendo do navegador que estiver usando, seja necessário desabilitar a segurança para poder baixar o aplicativo corretamente:

![FireShot Capture 064 - Release 2 2 0 20220919 Djoin parser   Citrix SSO Extractor · gentilki_ - github com](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/702b7a1e-da5b-49d3-b4d3-342c5f03c729)

3. Extrair a pasta do Mimikatz:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/efe75c2a-9853-459d-96aa-8bf440635202)

4. Abrir o PowerShell como adminstrador e mudar o diretório para onde se encontra o Mimikatz:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/6d35bd5c-6b1e-4c36-be93-5332ff6693a8)

5. Executar o comando `.\mimikatz.exe`:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/1bc6929d-1233-4932-b18c-b7500e707a81)

Ao verificarmos no dashboard do Wazuh e filtrarmos pelo nome do aplicativo Mimikatz, nada será encontrado. O Wazuh, por padrão, não cria logs de tudo o que acontece, apenas quando uma regra ou um alerta é acionado. Isso pode ser contornado editando o arquivo _ossec.conf_ para que ele crie logs de tudo, ou criar uma regra para eventos específicos, para que quando esse evento em particular acontecer, seja gerado um alerta, possibilitando que ele possa ser identificado no dashboard do Wazuh.

![FireShot Capture 065 - Wazuh - Wazuh - 192 168 0 86](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/6af05df2-e8a6-42cf-b561-fe154693d5da)

Neste caso, vamos modificar o arquivo _ossec.conf_. Na máquina virtual do Wazuh manager, digite os seguintes comandos:  

`cp /var/ossec/etc/ossec.conf ~/ossec-backup.conf` _#criando um backup_  
`nano /var/ossec/etc/ossec.conf`  

Com o comando `nano`, ele deve abrir o arquivo _ossec.conf_:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/ce5c1728-4222-43e6-a1ef-11d72b56dadf)

Vamos alterar as seguintes linhas, substituindo o argumento _no_ por _yes_:

```
<logall>no</logall>
<logall_json>no</logall_json>
```

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/fe2c2a85-0eba-49dc-9b3c-bd0db6f32615)

Feche o arquivo usando Ctrl+X, e depois pressionando Y.

Reinicie o serviço