## LAB Zabbix Active Response: Detecção e Bloqueio de SSH Brute Force
Este repositório documenta um projeto de implementação de uma arquitetura de Active Defense utilizando o Zabbix. O projeto demonstra a transição do monitoramento passivo para uma resposta automática de SOC, detectando ataques de força bruta no protocolo SSH e banindo o atacante via firewall (iptables) em tempo real.


## Arquitetura do Laboratório
O laboratório foi construído usando as seguintes ferramentas:

**Zabbix Server (Appliance)**: Orquestrador das triggers e ações de resposta.

**Alvo (Ubuntu Agent 24.04 LTS)**: Endpoint monitorado com Zabbix Agent (Active).

**Atacante (Kali Linux)**: Máquina utilizada para simular o ataque de força bruta.

## 1. Red Team

1.1 - Para simular um ataque brute force tentei por repetidas vezes o comando:

 ```bash
ssh root@192.168.1.7
```
![ataque](ataquecorreto.png)

## 2. Blue Team

Estruturei a detecção em 3 pilares que são eles:

**Ingestão de Dados**
  
Usei o seguinte arquivo como alvo de monitoramento:

 ```bash
/var/log/auth.log
```
Após isso criei o seguinte item no arquivo:

 ```bash
log[/var/log/auth.log,"Failed password",,,skip]
```
![ataque](configtrigger.png)

O parâmetro skip garante que o Zabbix ignore logs antigos e foque apenas no que está acontecendo "agora"

**Engenharia de Detecção**

Como eu não queria bloquear um usuário legitimo usei a seguinte lógica:

- Se dentro dessa janela o padrão Failed password for detectado 3 vezes ou mais, o evento é classificado como um ataque de força bruta em andamento.

![log](zabbix.png)

**Orquestração de Resposta**

Ao detectar o problema, o Zabbix executa um Remote Command que aciona o script de mitigação no host alvo. Para que a automação ocorra sem travar, o usuário zabbix foi configurado no sudoers com a flag NOPASSWD.

Script de Defesa:
Este script é o responsável por extrair o IP do atacante e aplicar a punição no firewall.

![script](codigo.png)

## 3. Resultados 

Aqui deixo alguns prints que comprovam os resultados do lab:

3.1 - Registro em Log de Auditoria: 

O script gera um log próprio para que o time de SOC possa auditar as defesas realizadas.

![resposta](logresposta.png)

3.2 - Banimento por Iptables

O IP do atacante (192.168.1.8) foi inserido automaticamente na regra de DROP.

![resposta](blacklist.png)

3.3 - Isolamento do Atacante

Como resultado final, o atacante perde completamente a comunicação com o servidor, sendo impossibilitado de realizar novos testes ou pings.

![resposta](pingtravado.png)

## 4. Conclusão

Este laboratório prova que a automação é a melhor aliada do analista de segurança. Enquanto um ataque de força bruta tentaria centenas de senhas, o sistema de defesa configurado encerra a ameaça logo na terceira tentativa, protegendo a integridade do servidor e reduzindo o tempo de resposta a incidentes (MTTR) para quase zero.



