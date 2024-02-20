## Objetivos
* Configurar corretamente o Wazuh;
* Enviar telemetria contendo [Mimikatz](https://www.sentinelone.com/cybersecurity-101/mimikatz/);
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