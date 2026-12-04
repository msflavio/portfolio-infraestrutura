\# Aula 01 — Configuração inicial de LAN no MikroTik RouterOS v7



\## Contexto

Laboratório com topologia composta por operadoras (Vivo e Claro), CPE, roteador MikroTik da contabilidade e um VPC (Virtual PC) para testes. O objetivo desta aula foi iniciar a configuração do roteador a partir do zero, começando pela rede local.



\## Objetivo

Configurar a LAN do roteador MikroTik, permitir acesso estável via ROMON/WinBox, criar o servidor DHCP e padronizar a identidade do roteador e os nomes das interfaces.



\## Etapas realizadas

1\. Acesso inicial ao roteador via WinBox.

2\. Ativação do ROMON para acesso estável durante o laboratório (`/tool romon set enabled=yes secrets=cursomikrotik`).

3\. Configuração do IP `192.168.1.1/24` na interface `ether2`.

4\. Criação do DHCP Server na `ether2`, com gateway `192.168.1.1`, faixa `.2` a `.254`, DNS `8.8.8.8` e `1.1.1.1` e lease time de 1 hora.

5\. Verificação do lease entregue ao VPC.

6\. Teste de conectividade com `ping 192.168.1.1`.

7\. Renomeação da identidade do roteador para `004-CONTABILIDADE\_BRASIL`.

8\. Padronização das interfaces: `ether1` → `ether1-link-vivo` e `ether2` → `ether2-rede-local`. Adição de comentários com informações do link e contato.



\## Evidências



\*\*Topologia do Laboratório:\*\*

!\[Topologia](assets/01-topologia.png)



\*\*Ativação do ROMON via Terminal e WinBox:\*\*

!\[ROMON Terminal](assets/02-romon-terminal.png)

!\[ROMON WinBox](assets/03-romon-winbox.png)



\*\*Configuração de IP na LAN:\*\*

!\[IP LAN](assets/04-ip-lan.png)



\*\*Servidor DHCP Configurado:\*\*

!\[DHCP Server](assets/05-dhcp-server.png)



\*\*Cliente recebendo IP via DHCP:\*\*

!\[VPC IP](assets/06-dhcp-vpc-ip.png)

!\[DHCP Leases](assets/07-dhcp-leases.png)



\*\*Teste de Conectividade (Ping):\*\*

!\[Ping Teste](assets/08-ping-teste.png)



\*\*Identidade e Interfaces Renomeadas:\*\*

!\[Identidade e Interfaces](assets/09-identidade-interfaces.png)



\## Resultado

O roteador passou a ter LAN configurada, DHCP funcional e acesso via IP estável. O VPC recebeu IP automaticamente e conseguiu se comunicar com o gateway. A padronização de nomes e comentários facilita a identificação em manutenções futuras.



\## Aprendizados

\- A conexão via MAC Address no WinBox é instável; após configurar IP e DHCP, o acesso deve ser feito via IP.

\- O DHCP entrega não apenas IP, mas também máscara, gateway e DNS.

\- Renomear interfaces preservando o nome original (ex: `ether1-link-vivo`) é mais seguro do que apagar o nome padrão.

\- Comentários em interfaces são úteis, mas não aparecem em todos os pontos do RouterOS; por isso o nome da interface deve conter a informação essencial.

