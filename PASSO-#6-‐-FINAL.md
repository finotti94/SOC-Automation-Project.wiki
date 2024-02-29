## Objetivos
* Conectar com o Shuffle (SOAR);
* Enviar um alerta para o TheHive;
* Enviar um alerta para o Analista de SOC via e-mail.

## Procedimentos de Configuração  

Vamos acessar o site do [Shuffle](https://shuffler.io), ir em Workflows > New Workflow, e seguir as configurações abaixo, depois clicar em Done:

![FireShot Capture 076 - Shuffle - Workflows - shuffler io](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/0b18c628-7468-4bf5-a017-7c5233616698)

Na área de trabalho do Shuffle, vá na aba inferior esquerda _Triggers_, procure pelo ícone do Webhook e arraste-o para a área de trabalho. Selecione o Webhook da área de trabalho e configure-o da seguinte forma:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/b79ef26b-982f-4a39-a2cd-32b6d8800060)

No parâmetro **Webhook URI**, vamos copiar o conteúdo para adicionarmos na configuração do arquivo _ossec.conf_ do Wazuh manager:  

`https://shuffler.io/api/v1/hooks/webhook_33c83568-4774-4be7-9e62-3bb510370415`  

No ícone laranja, iremos selecioná-lo e confirmar que está configurado como **repeat back to me** e no campo _Call_ clicar no símbolo de + e escolher a opção _Execution Argument_. Depois, salve o workflow:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/f877a4c8-25e4-4d40-8fa5-d96a11c88532)

Agora voltando para a máquina virtual do Wazuh manager, precisamos informar o Wazuh que iremos conectá-lo com o Shuffle. Abrimos o terminal para configurar o arquivo do _ossec.conf_:  

`nano /var/ossec/etc/ossec.conf`  

Adicionar as linhas de código logo abaixo de _</global>_ (lembrando de sempre tomar cuidado com os espaçamentos e recuos do código;):  

```
<integration>
   <name>shuffle</name>
   <hook_url>WEEBHOOK_URI_HERE</hook_url>
   <rule_id>100002</rule_id>
   <alert_format>json</alert_format>
</integration>
```

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/a571ed8d-1470-413d-a052-e2a6540735bc)

Colocamos a URL que copiamos do webhook do Shuffler no campo do _hook_url_ (tomar cuidado para que no final da URL seja colocado um espaço para que o fechamento do argumento do _</hook_url>_ não seja integrado à URL). Neste caso, usamos o _rule_id_ ao invés do que seria o originalmente _level_ para referenciarmos código que configuramos para a regra no Wazuh.

Feche o arquivo usando Ctrl+X, e depois pressionando Y.

Reinicie o serviço e verifique se o status dele está ativo usando os comandos:  

`systemctl restart wazuh-manager.service`  
`systemctl status wazuh-manager.service`  

Voltando ao Shuffle, selecione o webhook e clique em Start. Logo após, nos ícones inferiores, selecione _Show executions_ e em seguida _Test Workflow_:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/d71245c8-b60b-411c-8e35-6b2996377a33)

Na máquina virtual do cliente Windows, reinicie o mimikatz e retorne ao Shuffle. Na mesma tela onde mostra as execuções, clique em _Refresh Runs_, caso necessário, para ver se o alerta foi executado:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/458fe4e9-8ec1-4284-8ff6-1c8762ddc53b)

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/088ca9d2-89bd-4ce9-ac7d-4f1461139b7c)

***
1. 
1. 
1. 
1. 
1. 
***