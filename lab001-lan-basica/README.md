# Laboratório 01 — LAN Básica e Teste de Conectividade

## Objetivo
Montar uma rede local (LAN) simples no Cisco Packet Tracer, configurar endereçamento IPv4 estático e validar a comunicação entre os hosts.

## Topologia e Endereçamento
- **Dispositivos:** 1 Switch (`2960-24TT`), 2 PCs (`PC0` e `PC1`)
- **Cabeamento:** *Copper Straight-Through* (`FastEthernet0` dos PCs para interfaces `FastEthernet` do switch)
- **Rede / Máscara:** `192.168.10.0/24` (`255.255.255.0`)
- **PC0:** `192.168.10.10`
- **PC1:** `192.168.10.11`

## Evidências e Testes
- Configuração de IP estático em ambos os hosts.
- Validação de conectividade com `ping 192.168.10.11` a partir do `PC0` (0% de perda de pacotes).

![Topologia do laboratório](img/topologia.png)
![Teste de ping entre PC0 e PC1](img/ping.png)

## Arquivo da Simulação
- `lab001-lan-basica.pkt`
