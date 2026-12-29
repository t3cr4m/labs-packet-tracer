# Laboratório 02 — Roteamento entre LANs

Configuração de roteamento entre duas redes locais distintas (`192.168.10.0/24` e `192.168.20.0/24`) no Cisco Packet Tracer utilizando um roteador Cisco 2911, dois switches Catalyst 2960-24TT e dois hosts.

## Topologia e Endereçamento

| Dispositivo | Interface | Endereço IPv4 | Máscara de Sub-rede | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **PC0** | FastEthernet0 | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| **PC1** | FastEthernet0 | `192.168.20.10` | `255.255.255.0` | `192.168.20.1` |
| **Router0** | GigabitEthernet0/0 | `192.168.10.1` | `255.255.255.0` | N/A |
| **Router0** | GigabitEthernet0/1 | `192.168.20.1` | `255.255.255.0` | N/A |

## Passo a Passo

### 1. Posicionamento dos equipamentos
Disposição inicial dos dispositivos na área de trabalho (`PC0`, `Switch0`, `Router0`, `Switch1` e `PC1`).

![Equipamentos](lab002-Equipamentos.png)

### 2. Configuração IP dos hosts
Definição de endereço IPv4 estático, máscara `255.255.255.0` e *Default Gateway* apontando para o endereço da interface do `Router0` em cada sub-rede.

![Config PC0](lab002-Config_PC0.png)

![Config PC1](lab002-Config_PC1.png)

### 3. Configuração das interfaces do roteador
Na CLI do `Router0`, atribuição dos endereços IP às interfaces `GigabitEthernet0/0` e `GigabitEthernet0/1` e ativação com o comando `no shutdown`:

```cisco
enable
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
 end
write memory
```

![Config do Router](lab002-Config_Router.png)

> **Nota da CLI:** O primeiro `write memory` foi executado corretamente no modo privilegiado (`Router#`). A segunda tentativa dentro do modo de configuração global (`Router(config)#`) retornou `% Invalid input detected at '^' marker`, pois esse comando deve ser executado no modo privilegiado.

### 4. Verificação dos enlaces
Após a ativação das interfaces no `Router0`, todos os indicadores de ligação ficam verdes, confirmando que os links estão operacionais.

![Tudo funcionando](lab002-Tudo_funcionando.png)

## Testes de Conectividade

### Teste 1 — PC0 para o Default Gateway (`192.168.10.1`)
`ping` bem-sucedido com 4/4 pacotes recebidos (`0% loss`), validando a comunicação local entre o `PC0` e a interface `GigabitEthernet0/0` do roteador.

![Teste 1](lab002-Teste1.png)

### Teste 2 — PC0 para o PC1 (`192.168.20.10`)
`ping` entre redes distintas encaminhado pelo `Router0`. O primeiro pacote apresentou *Request timed out* (`25% loss` no primeiro ciclo), comportamento normal devido à resolução ARP inicial; nas execuções seguintes o retorno ocorre sem perdas.

![Teste 2](lab002-Teste2.png)

### Teste 3 — PC1 para o PC0 (`192.168.10.10`)
Validação do tráfego no sentido inverso, com 4/4 pacotes recebidos (`0% loss` e `TTL=127`), confirmando conectividade bidirecional entre as duas LANs.

![Teste inverso PC1 para PC0](lab002-Teste_inverso_PC1xPC0.png)

## Conceitos Consolidados
* Papel do **Default Gateway** para encaminhar tráfego destinado a redes fora da sub-rede local.
* Ativação administrativa de interfaces (`no shutdown`) em roteadores Cisco para subir o estado físico e de protocolo (`up/up`).
* Comportamento inicial do **ARP** no primeiro `ping` entre hosts de redes distintas.

## Arquivo da Simulação
- [lab002-roteamento-entre-lans.pkt](lab002-roteamento-entre-lans.pkt)

