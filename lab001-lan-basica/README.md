# Laboratório 01 — LAN Básica e Teste de Conectividade

## Objetivo
Montar uma rede local (LAN) simples no Cisco Packet Tracer, configurar endereçamento IPv4 estático e validar a comunicação entre os hosts.

## Topologia e Endereçamento
- **Dispositivos:** 1 Switch (`2960-24TT`), 2 PCs (`PC0` e `PC1`)
- **Cabeamento:** *Copper Straight-Through* (`FastEthernet0` dos PCs para interfaces `FastEthernet` do switch)
- **Rede / Máscara:** `192.168.10.0/24` (`255.255.255.0`)
- **PC0:** `192.168.10.10`
- **PC1:** `192.168.10.11`

## Passo a Passo e Evidências

### 1. Ligação física inicial (`PC0 e PC1` ao Switch)
Seleção da interface `FastEthernet0` no `PC0` para conexão via cabo *Copper Straight-Through* ao `Switch0`.

![1. Ligação PC0 ao Switch](lab001-lan-basica_conect-pc-0-ao-switch-fastethernet.png)

### 2. Configuração de IPv4 estático (`PC0`)
Definição manual do endereço `192.168.10.10` e da máscara `255.255.255.0` na interface `FastEthernet0` do `PC0` (com o `PC1` configurado na mesma rede em `192.168.10.11`).

![2. Configuração IPv4 PC0](lab001-lan-basica_config-ipv4-pc-0.png)

### 3. Estrutura da rede concluída
Visão geral da topologia montada com os links ativos entre `PC0`, `Switch0` (`2960-24TT`) e `PC1`.

![3. Estrutura da rede concluída](lab001-lan-basica_estrut-ok.png)

### 4. Teste de conectividade (`ping`)
Execução do comando `ping 192.168.10.11` a partir do *Command Prompt* do `PC0`, confirmando comunicação sem perda de pacotes (`0% loss`).

![4. Teste de ping entre PC0 e PC1](lab001-lan-basica_ping-test.png)

## Arquivo da Simulação
- [lab001-lan-basica.pkt](lab001-lan-basica.pkt)
