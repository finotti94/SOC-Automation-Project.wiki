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
## Workflow
1. Alerta do mimikatz enviado para o Shuffle;
1. Shuffle recebe alerta do mimikatz e extrai o hash SHA256 do arquivo;
1. Checar a reputação no site do [VirusTotal](https://www.virustotal.com/gui/home/upload);
1. Enviar detalhes para o TheHive para criar um alerta;
1. Enviar um e-mail para o analista SOC para se iniciar a investigação.
***

Para o próximo passo, devemos configurar o ícone Change Me como mostrado abaixo:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/64d1e226-5364-4440-b6cb-192c12972433)

* No campo Find Actions, busque e selecione a opção _Regex capture group_;
* No campo input data, clique no botão de + e escolha a opção _Execution Argument > title > text > win > system > hashes_;

Para o campo de _Regex_, teremos que buscar primeiro o valor de hash na janela de compilação:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/cef8de45-5bc0-41d7-a05f-bc25cf25c68f)

```
SHA1=E3B6EA8C46FA831CEC6F235A5CF48B38A4AE8D69,MD5=29EFD64DD3C7FE1E2B022B7AD73A1BA5,SHA256=61C0810A23580CF492A6BA4F7654566108331E7A4134C968C2D6A05261B2D8A1,IMPHASH=55EE500BB4BDFC49F27A98AE456D8EDF
```

Usando o ChatGPT para criar um prompt pedindo para criar um regex que possa encontrar o valor do SHA256, temos que:  

Prompt:  
```
Create a regex to parse the sha256 value:

SHA1=E3B6EA8C46FA831CEC6F235A5CF48B38A4AE8D69,MD5=29EFD64DD3C7FE1E2B022B7AD73A1BA5,SHA256=61C0810A23580CF492A6BA4F7654566108331E7A4134C968C2D6A05261B2D8A1,IMPHASH=55EE500BB4BDFC49F27A98AE456D8EDF
```
![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/22ae5af6-cfb5-49fd-a82b-da97b5a9f907)

Copie o código e cole na configuração do Shuffle:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/73e6ff58-d296-4409-99a8-ff4dc8aebdef)

Na aba lateral direita escrito _Explore runs_, selecione o ícone do Webhook (caso ele não esteja selecionado) e clique em _Rerun worflow_:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/6b156743-03a2-452b-aeb9-b5aba8cdda70)

Após a recompilação, selecione a seta ao lado do ícone azul. Como mostrado, o valor de hash do SHA256 foi detectado:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/ad2b487b-52cd-4e63-9f1c-4587b7ecdae2)

Agora que conseguimos extrair o valor de hash do arquivo, podemos enviar automaticamente para o VirusTotal para checarmos a reputação dele. Ao entrar no site do [VirusTotal](https://www.virustotal.com/gui/home/upload), será necessário criar uma conta. Com ela criada, clique no avatar do usuário e selecione a opção _API key_. Ele te levará até esta tela:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/39c5a9d2-2400-4e19-ad9e-6cb7b1c2f159)

Copie o API key e salve-o, iremos usá-lo mais à frente. Voltando para o Shuffle, selecionamos o ícone azul, e nas opções renomearemos o _Change Me_ para **SHA256_REGEX**. Ao lado esquerdo, iremos buscar pelo aplicativo do VirusTotal e clicar nela para que seja ativada:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/8366794c-4230-4c96-a9ac-008105777fb2)

Após isso, arrastamos a ferramenta do VirusTotal para a área de trabalho. Nas configurações, iremos fazer o seguinte:

* Substituímos o nome por VirusTotal;
* No campo _Find Actions_, como estamos procurando pelo valor de hash, selecionamos a opção _Get a hash report_;
* No campo Id, clique no botão de + e escolha a opção _Execution Argument > SHA256_REGEX > success > group_0 > list:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/2a3ecb81-0c0c-4cb0-8a9e-2fda8e402880)

* Em _Authentication_, selecionamos o sinal de + ao lado e inserimos a API key que copiamos anteriormente:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/1be3dfaa-e15b-422b-a761-4ef17a2dcf51)

No final, devemos ter essas configurações:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/f03c1d2c-35dd-4848-810d-b34d7bdc3c26)

Novamente, na aba lateral direita escrito _Explore runs_, selecione o ícone do Webhook (caso ele não esteja selecionado) e clique em _Rerun worflow_. Ele deve apresentar esta tela:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/fd89a520-7b32-4a10-a55d-f1aaff38aa99)

Se ampliarmos o caminho _body > data > attributes > last_analysis_stats_, teremos esta janela:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/adbecf26-8d2c-4e0c-a54a-eca94a438bff)

Isso significa que se olharmos para o parâmetro malicious, houveram 61 escaneamentos que detectaram que este arquivo é malicioso. Se procurarmos pelo valor do hash no próprio site do VirusTotal, podemos comparar que as informações batem:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/5619cf24-3318-4c5d-b9fb-e9f60f0e3146)


***
## Antes de Prosseguir, Realize esta Etapa

1. Antes de prosseguirmos, vamos criar uma nova organização e um novo usuário para ela. Ao entrar no TheHive, na tela inicial, no canto superior esquerdo, clique no botão de + e podemos preencher com as informações (nome e descrição) e as opções abaixo padrão.

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/94534fec-cd94-4795-bc3c-2c843df97ddd)

2. Após tê-la criado, entre nela e selecione a opção "Add User". Iremos adicionar dois usuários:

   2.1. O primeiro, clicando no botão de + no canto superior esquerdo, será configurado da seguinte maneira:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/0d70dff1-14fb-4a4c-a49b-4a45b27a6ee0)

   2.2. O segundo, clicando no botão de + no canto superior esquerdo, será configurado da seguinte maneira:  

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/92bcaa7f-1250-45cb-a114-c646e0f8a24d)

3. Próximo passo será configurar as senhas para os dois usuários. Para o primeiro, selecionamos preview ao passar o cursor no usuário **thehive-test** e lá embaixo selecionamos _set new password_ (para este caso, colocamos **thehivetest123**):

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/d17c6212-f779-4968-b8e6-fe1cd02e6a52)

Para o usuário **SOAR**, seguimos o mesmo passo, com a diferença que para este iremos selecionar a opção _create_ abaixo do API key, a qual utilizaremos mais tarde para nos autenticar com o Shuffle (chave API neste caso será **cFxxz9x9OhnRTtbr4bfrcr9sPikk3O89**):

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/86d3889c-a998-42b4-9d0b-951bcb317fd7)

***

Agora iremos configurar o TheHive no Shuffle para que ele possa criar um alerta para realizar o gerenciamento de caso. No Shuffle, procure pelo TheHive e arraste-o para a área de trabalho:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/66ff72a2-29a7-4d36-aa86-687697247c73)

Ao selecionar o ícone do TheHive, na aba lateral de configurações, iremos selecionar o + perto da aba de _Authentication_ e entrar com a chave API criada nos passos anteriores e com o IP do TheHive e clicar em _submit_:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/712a9bde-f90e-41ab-8c76-6b0ec76e3f7d)

**API key: 2R9Yacf5Vpa+0JHApcLQ2477JblD9qSV**  
**URL: http://192.168.0.88:9000**

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/3fd9c325-df71-4dd3-b877-500e2f9feba9)

Seguindo, iremos continuar configurando alguns campos do TheHive (lembrar antes de conectar o VirusTotal ao TheHive, exatamente nesta ordem):

* Find Actions: Create alert
* Title: $exec.title
* Tags: ["T1003"]
* Summary: Mimikatz activity detection on host:$exec.text.win.system.computer and the proccess ID is$exec.text.win.system.processID and the command line * is:$exec.text.win.eventdata.commandLine
* Severity: 2
* Type: Internal
* Tlp: 2
* Status: New
* Sourceref: \"Rule: 100002\"
* Source: Wazuh
* Pap: 2
* Flag: false
* Description: Mimikatz Detected on host:$exec.text.win.system.computer from user:$exec.all_fields.data.win.eventdata.user
* Date: $exec.text.win.eventdata.utcTime

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/eb39a7bc-1f3a-40f3-b1c8-59e5c451992f)
![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/df841864-6000-4285-9c2b-0893933723a6)
![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/ae2be3c4-259d-4029-ad5e-501ab5191a32)
![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/e2a9f5bc-dec4-4e91-9499-a43f94754011)
![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/b2005184-ab54-4c60-928d-c8b148ec0862)




