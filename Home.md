
# PASSO #1 - CONFIGURAÇÃO DAS MÁQUINAS VIRTUAIS

## Cliente Windows 10
> Imagem do SO: [Windows](https://www.microsoft.com/en-ca/software-download/windows10)  
> Login: Cliente  
> Senha: cliente

1. Baixar o [sysmon](https://learn.microsoft.com/pt-br/sysinternals/downloads/sysmon) e extrair a pasta compactada;  

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/bb32878c-7b59-4bb1-b095-c90c8e1518e0)

2. Entrar no [link](https://github.com/olafhartong/sysmon-modular/tree/master), procurar o arquivo _sysmonconfig.xml_, selecionar a opção Raw e salvar (aqui salvo como _sysmonconfig.xml_) dentro da pasta do Sysmon previamente descompactada;

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/25892c0b-b698-45e1-b667-8c733aebefe4)
  
![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/21228bc7-a640-4601-8d55-f2e11e3cfc90)

3. Abrir o PowerShell (como administrador) e entrar como os seguintes comandos:

`cd 'C:\Users\Usuario\Downloads\Sysmon'`  
`.\Sysmon64.exe -i .\sysmonconfig`

Uma janela aparecerá, basta clicar em Aceitar.

![powershell_3](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/6385db7b-c3c5-4ca4-9839-e7bf6e458608)

Para checar se o sysmon está realmente instalado, vá em **Serviços** e procure por _Sysmon64_:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/fdad180b-350c-45cd-8ce9-3b8c101ce9fd)

Ou ainda, abrir o **Visualizador de Eventos**, ir em **Logs de Aplicativos e Serviços/Microsoft/Windows** e buscar pelo _Sysmon_:

![image](https://github.com/finotti94/SOC-Automation-Project/assets/7770279/584a323c-47b1-4c43-8558-3e5a56057831)

## Wazuh
> Imagem do SO: [Ubuntu](https://ubuntu.com/download/desktop)  
> Login: Cliente  
> Senha: cliente

## TheHive
> Imagem do SO: [Ubuntu](https://ubuntu.com/download/desktop)  
> Login: Cliente  
> Senha: cliente