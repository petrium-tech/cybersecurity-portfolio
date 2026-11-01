# LAB-00-KALI: Network Architecture and Interface Configuration Baseline

**Language: English (EN-US)**

**Document Navigation:**

* [English Version](#lab-00-kali-network-architecture-and-interface-configuration-baseline)
* [Portuguese Version - PT-BR](#lab-00-kali-arquitetura-de-rede-e-configuração-de-interfaces)

## 1. Scope and Design Principles
This document formalizes the Layer 2 (Data Link) and Layer 3 (Network) configuration implemented for the Cyber Range offensive and network sensor node (`kali-cyberrange`). Built to mirror and interact directly with the base target server (`srv-linux-base` from `00-cyber-range`), the architecture enforces the same Dual-NIC segregation model:
- **Shared Layer 2 Experimentation Segment:** `kali-cyberrange` (`192.168.56.20/24`) attaches to the exact same `VirtualBox Host-Only Ethernet Adapter` as `srv-linux-base` (`192.168.56.10/24`), enabling direct Layer 2 ARP resolution, packet capture (`tcpdump`/`Wireshark`), and security testing without traversing external networks.
- **Deterministic Addressing:** Static IPv4 allocation (`192.168.56.20/24`) via `/etc/network/interfaces` (`ifupdown`) prevents DHCP lease drift and automatically instructs `NetworkManager` to leave laboratory interfaces under deterministic `ifupdown` control.
- **Single Default Gateway Hygiene:** Only `eth0` (NAT) receives a default route (`10.0.2.2`), ensuring outbound package updates never conflict with internal Cyber Range traffic on `eth1`.

---

## 2. Layer 2 / Layer 3 Interface Specification Matrix

### Interface `eth0` (Hypervisor NAT)
- **Functional Purpose:** Controlled outbound Internet transit for Kali repository updates (`apt`), tool installation, and NTP synchronization.
- **Virtual Switch Mode:** VirtualBox NAT Engine.
- **IPv4 Configuration:** Dynamic (`DHCP`).
- **IPv4 Assigned Address:** `10.0.2.15/24`.
- **Default Gateway:** `10.0.2.2`.
- **Hardware Address (MAC):** `08:00:27:2b:bd:7f` (Intel PRO/1000 MT Desktop `82540EM`).
- **MTU:** 1500 bytes.
- **Security Constraint:** Isolated from inbound LAN connections; no port-forwarding rules configured.

### Interface `eth1` (Hypervisor Host-Only Private Segment)
- **Functional Purpose:** Administrative SSH management from WSL2, offensive security operations, and Layer 2/Layer 3 traffic analysis with `srv-linux-base` (`192.168.56.10`).
- **Virtual Switch Mode:** `VirtualBox Host-Only Ethernet Adapter` (Shared isolated vSwitch).
- **IPv4 Configuration:** Static (`ifupdown` declaration in `/etc/network/interfaces`).
- **IPv4 Assigned Address:** `192.168.56.20/24`.
- **Subnet Mask:** `255.255.255.0` (`/24` CIDR prefix).
- **Peer Nodes on Segment:**
  - `192.168.56.1` — Windows 11 Host vSwitch Interface (Transit Gateway for WSL2).
  - `192.168.56.10` — `srv-linux-base` (Debian 12 Minimal Target Node).
  - `192.168.56.20` — `kali-cyberrange` (Kali Linux Offensive/Sensor Node).
- **Default Gateway:** None (Deliberately unassigned).
- **Hardware Address (MAC):** `08:00:27:82:ab:a5` (Intel PRO/1000 MT Desktop `82540EM`).
- **MTU:** 1500 bytes.

---

## 3. Persistent Operating System Declarations

To guarantee identical network management behavior between `srv-linux-base` and `kali-cyberrange`, interface persistence is declared in `/etc/network/interfaces` (versioned in [`configs/interfaces`](../configs/interfaces)):

```text
source /etc/network/interfaces.d/*

# Loopback interface
auto lo
iface lo inet loopback

# Interface 1: NAT (Controlled Outbound Internet Transit)
auto eth0
iface eth0 inet dhcp

# Interface 2: Host-Only (Isolated Cyber Range Segment)
auto eth1
iface eth1 inet static
    address 192.168.56.20
    netmask 255.255.255.0
```

---

## 4. Routing Table Architecture and Empirical Transit Telemetry

### Guest Linux Kernel Routing Table (`kali-cyberrange`)
Inspected via `ip route`:
- `default via 10.0.2.2 dev eth0 proto dhcp src 10.0.2.15 metric 100`
- `10.0.2.0/24 dev eth0 proto kernel scope link src 10.0.2.15 metric 100`
- `192.168.56.0/24 dev eth1 proto kernel scope link src 192.168.56.20`

### Empirical Layer 2 ARP & Layer 3 TTL Observations (`commands/network-baseline.txt`)
During the initial ICMP validation from WSL2 (`ping -c 3 192.168.56.20`), two network engineering behaviors were empirically verified:
1. **ARP Resolution Latency Drop:** Packet 1 (`icmp_seq=1`) exhibited an RTT of `9.29 ms` due to the initial Layer 2 broadcast ARP Request/Reply exchange for MAC `08:00:27:82:ab:a5`. Subsequent packets (`icmp_seq=2`, `icmp_seq=3`) dropped to `2.16 ms` and `1.78 ms` once the ARP cache entry was populated.
2. **Inter-Hypervisor Router Hop (`ttl=63`):** Linux ICMP Echo Replies originate with a default IPv4 Time-To-Live of `TTL=64`. Observing `ttl=63` at the WSL2 receiver confirms the single Layer 3 routing hop across the Windows 11 host boundary (`64 - 1 = 63`).

---

# LAB-00-KALI: Arquitetura de Rede e Configuração de Interfaces

**Idioma: Português do Brasil (PT-BR)**

**Navegação do Documento:**

* [Versão em Inglês - EN](#lab-00-kali-network-architecture-and-interface-configuration-baseline)
* [Versão em Português - PT-BR](#lab-00-kali-arquitetura-de-rede-e-configuração-de-interfaces)

## 1. Escopo e Princípios de Arquitetura
Este documento formaliza a arquitetura e a configuração de rede nas Camadas 2 (Enlace de Dados) e 3 (Rede) implementadas para o nó ofensivo e sensor de rede do Cyber Range (`kali-cyberrange`). Projetado para espelhar e interagir diretamente com o servidor alvo base (`srv-linux-base` do `00-cyber-range`), o modelo aplica a mesma segregação Dual-NIC:
- **Segmento de Experimentação Camada 2 Compartilhado:** A máquina `kali-cyberrange` (`192.168.56.20/24`) conecta-se exatamente ao mesmo switch virtual `VirtualBox Host-Only Ethernet Adapter` que o servidor `srv-linux-base` (`192.168.56.10/24`), viabilizando resolução ARP direta em Camada 2, captura de pacotes (`tcpdump`/`Wireshark`) e testes de segurança sem transitar pela rede física.
- **Endereçamento Determinístico:** A alocação estática de IPv4 (`192.168.56.20/24`) via `/etc/network/interfaces` (`ifupdown`) elimina variações de DHCP e instrui automaticamente o `NetworkManager` a não interferir nas interfaces do laboratório.
- **Higiene de Gateway Padrão Único:** Apenas a interface `eth0` (NAT) recebe rota padrão (`10.0.2.2`), garantindo que atualizações externas nunca entrem em conflito com o tráfego interno do Cyber Range na `eth1`.

---

## 2. Matriz de Especificação das Interfaces (Camadas 2 e 3)

### Interface `eth0` (Modo NAT do Hypervisor)
- **Finalidade Funcional:** Trânsito de saída controlado para atualização de repositórios Kali (`apt`), instalação de ferramentas e sincronização de relógio (NTP).
- **Modo do Switch Virtual:** NAT nativo do Oracle VirtualBox.
- **Configuração IPv4:** Dinâmica (`DHCP`).
- **Endereço IPv4 Atribuído:** `10.0.2.15/24`.
- **Gateway Padrão:** `10.0.2.2`.
- **Endereço Físico (MAC):** `08:00:27:2b:bd:7f` (Intel PRO/1000 MT Desktop `82540EM`).
- **MTU:** 1500 bytes.
- **Restrição de Segurança:** Isolada de conexões de entrada provenientes da LAN física; sem regras de redirecionamento de portas.

### Interface `eth1` (Modo Host-Only / Segmento Privado do Cyber Range)
- **Finalidade Funcional:** Gerenciamento administrativo via SSH a partir do WSL2, operações de segurança ofensiva e análise de tráfego Camada 2/Camada 3 com o `srv-linux-base` (`192.168.56.10`).
- **Modo do Switch Virtual:** `VirtualBox Host-Only Ethernet Adapter` (vSwitch privado compartilhado).
- **Configuração IPv4:** Estática (declaração `ifupdown` em `/etc/network/interfaces`).
- **Endereço IPv4 Atribuído:** `192.168.56.20/24`.
- **Máscara de Sub-rede:** `255.255.255.0` (prefixo CIDR `/24`).
- **Nós Presentes no Segmento (`192.168.56.0/24`):**
  - `192.168.56.1` — Interface vSwitch do Host Windows 11 (Gateway de trânsito para o WSL2).
  - `192.168.56.10` — `srv-linux-base` (Nó Alvo / Base Debian 12 Minimal).
  - `192.168.56.20` — `kali-cyberrange` (Nó Ofensivo e Sensor Kali Linux).
- **Gateway Padrão:** Nenhum (deliberadamente não atribuído).
- **Endereço Físico (MAC):** `08:00:27:82:ab:a5` (Intel PRO/1000 MT Desktop `82540EM`).
- **MTU:** 1500 bytes.

---

## 3. Declaração Persistente no Sistema Operacional

Para garantir comportamento idêntico de gerenciamento de rede entre `srv-linux-base` e `kali-cyberrange`, a persistência das interfaces é declarada em `/etc/network/interfaces` (versionada em [`configs/interfaces`](../configs/interfaces)):

```text
source /etc/network/interfaces.d/*

# Loopback interface
auto lo
iface lo inet loopback

# Interface 1: NAT (Controlled Outbound Internet Transit)
auto eth0
iface eth0 inet dhcp

# Interface 2: Host-Only (Isolated Cyber Range Segment)
auto eth1
iface eth1 inet static
    address 192.168.56.20
    netmask 255.255.255.0
```

---

## 4. Arquitetura da Tabela de Roteamento e Telemetria Empírica de Trânsito

### Tabela de Roteamento do Kernel Linux (`kali-cyberrange`)
Inspecionada via `ip route`:
- `default via 10.0.2.2 dev eth0 proto dhcp src 10.0.2.15 metric 100`
- `10.0.2.0/24 dev eth0 proto kernel scope link src 10.0.2.15 metric 100`
- `192.168.56.0/24 dev eth1 proto kernel scope link src 192.168.56.20`

### Observações Empíricas de ARP (Camada 2) e TTL (Camada 3) (`commands/network-baseline.txt`)
Durante a validação inicial de ICMP a partir do WSL2 (`ping -c 3 192.168.56.20`), dois comportamentos clássicos de engenharia de redes foram comprovados na prática:
1. **Queda de Latência após Resolução ARP:** O pacote 1 (`icmp_seq=1`) apresentou tempo de resposta (RTT) de `9.29 ms` devido à troca inicial de mensagens ARP Request/Reply em broadcast na Camada 2 para descobrir o MAC `08:00:27:82:ab:a5`. Nos pacotes seguintes (`icmp_seq=2` e `icmp_seq=3`), o RTT caiu para `2.16 ms` e `1.78 ms`, pois o endereço físico já se encontrava registrado no cache ARP.
2. **Salto de Roteamento Inter-Hypervisores (`ttl=63`):** Respostas ICMP no Linux partem com `TTL=64` por padrão. A recepção com `ttl=63` no terminal WSL2 comprova empiricamente o salto único de roteamento na Camada 3 através do host Windows 11 (`64 - 1 = 63`).
