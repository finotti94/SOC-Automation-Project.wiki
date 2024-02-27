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

Reinicie o serviço usando o comando:  

`systemctl restart wazuh-manager.service`

Com isso, estaremos forçando o Wazuh a começar a arquivar todos os logs que ele fizer e colocá-los em um arquivo. Este arquivo localiza-se no diretório `/var/ossec/logs/archives`:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/f03cd51b-7dd0-41b9-bd86-ec6b89a1779d)

Para que o Wazuh possa começar a alimentar esses logs, precisamos alterar algumas configurações no arquivo _filebeat.yml_. Para isso, entramos com o seguinte comando:  

`nano /etc/filebeat/filebeat.yml`  

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/f8d2fa59-8b2b-41ec-967a-fb9639fbe3b3)

Substitua a condição do _archives_ para _true_:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/2014a8c1-8bd8-4b04-bee7-db8cdd673c0f)

Feche o arquivo usando Ctrl+X, e depois pressionando Y.

Reinicie o serviço usando o comando:  

`systemctl restart filebeat`

***
## Antes de Prosseguir, Realize esta Etapa

1. No dashboard do Wazuh, selecione o **Menu**, embaixo de **Management* *selecione **Stack Management**:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/7229112e-fcf2-4e0e-a975-8c2fd626fbeb)

2. Em **Index Patterns**, selecione **Create index pattern**:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/2f7f0151-8dc9-4158-8c4d-6c8e2e14887e)

3. Colocaremos como nome **wazuh-archives*** (com o asterisco), e na próxima página o **Time field** como **timestamp**, e **Create index**:

![FireShot Capture 069 - Create index pattern - Wazuh - 192 168 0 86](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/46ddd3cf-2e71-45b1-aa51-36c60e2f22a5)

![FireShot Capture 069 - Create index pattern - Wazuh - 192 168 0 87](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/8fbd0946-7c86-4414-859e-c599454052a2)

![FireShot Capture 070 - wazuh-archives_ - Wazuh - 192 168 0 86](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/2f74300c-68ea-4933-8e9d-f4686a192a7c)

***

Para checar se tudo está certo, vamos verificar se o arquivo archives.json gerou algum log para o mimikatz usando o comando:  

`cat archives.json | grep -i mimikatz` _#imprime o conteúdo no terminal, procurando pela palavra-chave mimikatz desconsiderando case-sensitive_

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/910f7cda-874c-4ff2-920a-85e3d9c22d60)

Neste caso, não foi gerado nenhum log, consequentemente não conseguiremos visualizá-lo no dashboard do Wazuh. Por isso, teremos que rodar o mimikatz no cliente Windows novamente:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/786b1f9f-49ff-4667-aa11-d3c4d5fd0cfd)

Para nos certificarmos que o mimikatz está sendo capturado pelo sysmon, abrimos o Visualizador de Eventos e vamos em **Logs de Aplicativos e Serviços/Microsoft/Windows/Sysmon**. Selecionando o log _Operational_, no menu de ações, podemos usar o _Filtrar Log Atual_ e digitar 1 no campo de identificação de evento (esta identificação é para associar criações de processos):

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/523df606-68d3-406f-a72e-2e3bd6b2a485)

Buscando os eventos, conseguimos ver que o sysmon está conseguindo capturar:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/c761f9ae-fb04-4479-9091-47966986fcf2)

Configuramos no arquivo _ossec.conf_ para jogar os dados que o sysmon gera para o Wazuh, por isso, agora podemos refazer os passos anteriores e checar se os arquivos de log do Wazuh capturaram o mimikatz. Na máquina virtual do Wazuh manager, executamos o comando abaixo novamente:

`cat archives.json | grep -i mimikatz`

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/22e98524-a07d-4639-863f-9d01aba109f3)

Podemos notar que alguns dados referente ao mimikatz foram coletados, por conta disso, podemos voltar ao dashboard do Wazuh e filtrar por ele para ver se é retornado algum log. Abrindo o menu do dashboard, vá em _Discover_, e ao abrir a página, altere o filtro que está para _wazuh-alerts*_ para o que criamos anteriormente _wazuh-archives*_:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/9c534c5e-2ee5-4b61-a9cd-3776dff263e5)

![FireShot Capture 071 - Discover - Wazuh - 192 168 0 86](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/a77c1b4c-69f8-4494-9929-868069fda4f2)

Filtrando pela palavra-chave mimikatz, temos nossos resultados de busca:

![FireShot Capture 072 - Discover - Wazuh - 192 168 0 86](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/ab12335b-979d-41de-82fe-e871ba2db7a4)

## Criando Regras e Alertas

Lembrando que, para nós, o que interessa é a opção que possui como _eventID_ o valor 1, pois para o sysmon, esse evento é o que nos mostra a [criação de processos](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?source=Sysmon&eventID=1).  

Ao expandir o evento, ele nos informará alguns campos de informação sobre o mimikatz. Para podermos criar um alerta, usaremos o campo __data.win.eventdata.originalFileName_. Este campo é imutável, e não pode ser alterado para tentar burlar o alerta, diferente do campo _data.win.eventdata.image_, o qual se usássemos como parâmetro, ele poderia facilmente ser alterado e assim nunca disparar o alerta:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/1ff2300e-73d7-4aaa-beb2-775d39d2e94d)

Para começarmos a criar alertas, vamos até o menu com a seta para baixo e selecionar Management > Rules > Manage rules files:

![FireShot Capture 073 - Wazuh - Wazuh - 192 168 0 86](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/d96b1b66-d864-4fff-aaa6-05976fbc3d2b)

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/67b7f13d-acb9-4dc6-8fa8-e71b7b4e3290)

Por estarmos atrás do eventID 1 como dito anteriormente, na barra de pesquisa, iremos procurar pelo sysmon e escolher a opção _0800-sysmon_id_1.xml_:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/0fdb6606-6842-4d38-b74b-d40491ca3c95)

Acessamos o conteúdo do arquivo usando o botão do lado direito e copiamos uma parte do código para podermos montar nossa própria regra personalizada:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/78a10793-45d4-4af4-a55f-09bb5d5cb47a)

Voltando à tela anterior, agora iremos em Custom rules, ao lado da barra de pesquisa, e editaremos o arquivo local_rules.xml, colando a parte do código que acabamos de copiar:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/58c813c0-b883-402d-9c8c-a9b53e64705e)

Algumas considerações importantes:  
* Sempre tomar cuidado com os espaçamentos e recuos do código;
* O campo do _id_ sempre se iniciarão a partir de 100000;
* O campo do _level_ mede a severidade, quanto maior o número, maior o grau de importância, podendo chegar até o máximo de 15;
* Para o campo de _name_, tomar cuidado com caracteres maiúsculas e minúsculas, já que ele é case sensitive.

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/9bc4ec0b-89fa-4138-9978-8ad7445ff77e)

Explicando o código editado:  
* Colocamos no _id_ o valor 100002 como continuação da regra acima;
* No campo _level_ colocamos o valor 15 como prioridade máxima;
* _win.eventdata.originalFileName_ deve estar escrito corretamente, considerando suas maiúsculas e minúsculas;
* O código irá procurar o exato nome do executável mimikatz.exe procurando pelo nome original;
* Remover o campo _<options>no_full_log</options>_ pois queremos que sejam feitos os logs;
* No campo _description_ será colocado a etiqueta de aviso a ser exibida;
* No campo _id_ colocamos o valor T1003, que é caracterizado como [credential dump](https://attack.mitre.org/techniques/T1003/), e pelo o que o mimikatz é conhecido por fazer;  

Após configurar o código corretamente, salve o arquivo e reinicie o Wazuh clicando no botão Restart que aparecerá automaticamente:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/a7f18d20-26a7-429f-a495-29ab3679c0be)

Voltamos para a máquina virtual do cliente Windows. Para teste, iremos alterar o nome do aplicativo do mimikatz para comprovar se o alerta será emitido quando ele for executado:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/619ead39-dc8d-4ed6-8eb7-4876382d8dd9)

No PowerShell, vamos reiniciar o mimikatz, agora com nome diferente:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/97947e05-ce19-4a13-912b-3492a328d4dd)

Voltando ao dashboard do Wazuh, você pode verificar que o alerta foi emitido, e ao expandir o alerta, pode-se verificar o nome original do aplicativo e também o nome que alteramos:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/01ff27c0-6742-4fc5-a0fd-a66269084bd3)

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/c172b2fc-ff59-4dd3-bc98-e664badcd8b8)

