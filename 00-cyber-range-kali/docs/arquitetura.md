# LAB-00-KALI: Dual-Node Cyber Range Architecture and Trust Boundaries

**Language: English (EN-US)**

**Document Navigation:**

* [English Version](#lab-00-kali-dual-node-cyber-range-architecture-and-trust-boundaries)
* [Portuguese Version - PT-BR](#lab-00-kali-arquitetura-dual-node-do-cyber-range-e-fronteiras-de-confiança)

## 1. Architectural Evolution: From Single Target to Dual-Node Cyber Range
While `00-cyber-range` established the isolated foundation and the base Debian target server (`srv-linux-base`), `00-cyber-range-kali` completes the operational topology by introducing a dedicated offensive security and network sensor node (`kali-cyberrange`) into the **same isolated Layer 2 virtual switch (`192.168.56.0/24`)**. This enables realistic attacker-versus-defender experimentation, protocol dissection, and intrusion detection without traversing the host physical LAN.

---

## 2. Integrated Logical Topology Specification

```text
+---------------------------------------------------------------------------------------+
|                                   WINDOWS 11 HOST                                     |
|                                                                                       |
|   +-----------------------+                   +-----------------------------------+   |
|   |   WSL2 (Ubuntu ZSH)   |                   |  VirtualBox Host-Only Adapter     |   |
|   |   Unified SSH Plane   | ----------------> |  IP: 192.168.56.1/24              |   |
|   |   (id_cyberrange)     |  (Static Route +  |  MAC: 0a:00:27:00:00:09           |   |
|   +-----------------------+   Source NAT)     +-----------------+-----------------+   |
|                                                                 |                     |
+-----------------------------------------------------------------|---------------------+
                                                                  |
               [ ISOLATED LAYER 2 vSWITCH: 192.168.56.0/24 (TTL=64 PEER LINK) ]
                                                                  |
                  +-----------------------------------------------+---------------+
                  |                                                               |
                  v                                                               v
+-----------------------------------------+     +-----------------------------------------+
| TARGET NODE: srv-linux-base (Debian 12) |     | OFFENSIVE/SENSOR NODE: kali-cyberrange  |
|                                         |     |                                         |
|  +-----------------------------------+  |     |  +-----------------------------------+  |
|  | enp0s8 (Host-Only)                |  |     |  | eth1 (Host-Only)                  |  |
|  | IP: 192.168.56.10/24              | <=======> | IP: 192.168.56.20/24              |  |
|  | MAC: 08:00:27:a7:3a:d2            |  | L2  |  | MAC: 08:00:27:82:ab:a5            |  |
|  +-----------------------------------+  | ARP |  +-----------------------------------+  |
|                                         |     |                                         |
|  +-----------------------------------+  |     |  +-----------------------------------+  |
|  | enp0s3 (NAT Engine)               |  |     |  | eth0 (NAT Engine)                 |  |
|  | IP: 10.0.2.15/24 (GW: 10.0.2.2)   |  |     |  | IP: 10.0.2.15/24 (GW: 10.0.2.2)   |  |
|  | MAC: 08:00:27:86:49:a4            |  |     |  | MAC: 08:00:27:2b:bd:7f            |  |
|  +-----------------+-----------------+  |     |  +-----------------+-----------------+  |
+--------------------|--------------------+     +--------------------|--------------------+
                     |                                               |
                     v                                               v
        [ Isolated VBox NAT Instance 1 ]                [ Isolated VBox NAT Instance 2 ]
```

---

## 3. Multi-Node Specification Matrix

| Component | Technical Role | Interface | IPv4 / CIDR | Hardware MAC |
| :--- | :--- | :--- | :--- | :--- |
| **WSL2 Admin Terminal** | Unified Control Plane (ZSH) | `eth0` | Hyper-V NAT | Dynamic |
| **Windows 11 vSwitch** | Transit Router / Host Endpoint | Host-Only | `192.168.56.1/24` | `0a:00:27:00:00:09` |
| **`srv-linux-base`** | Defensive / Target Server | `enp0s8` (Host-Only) | `192.168.56.10/24` | `08:00:27:a7:3a:d2` |
| **`srv-linux-base`** | Outbound Patching Pipe | `enp0s3` (NAT) | `10.0.2.15/24` | `08:00:27:86:49:a4` |
| **`kali-cyberrange`** | Offensive & Traffic Sensor Node | `eth1` (Host-Only) | `192.168.56.20/24` | `08:00:27:82:ab:a5` |
| **`kali-cyberrange`** | Outbound Tooling/Update Pipe | `eth0` (NAT) | `10.0.2.15/24` | `08:00:27:2b:bd:7f` |

> **Architectural Note on Identical `10.0.2.15/24` NAT Addresses:** Each VirtualBox VM in standard `NAT` mode operates behind its own private, independent user-mode NAT engine (`10.0.2.0/24`, gateway `10.0.2.2` with virtual MAC `52:54:00:12:35:00`). Consequently, both VMs safely lease `10.0.2.15/24` on their respective NAT interfaces without IP collision, while communicating with each other exclusively across the shared `192.168.56.0/24` Host-Only switch.

---

## 4. Empirical Verification of Layer 2 vs. Layer 3 Boundaries

The telemetry recorded in [`commands/network-baseline.txt`](../commands/network-baseline.txt) proves two distinct communication paths within the Cyber Range:
1. **Cross-Hypervisor Management Path (WSL2 -> Kali = `ttl=63`):** Packets originating from WSL2 traverse the Windows 11 routing table (which decrements TTL from `64` to `63` and applies Source NAT as `192.168.56.1`).
2. **Intra-Range Peer Path (Kali `192.168.56.20` <-> Debian `192.168.56.10` = `ttl=64`):** Packets exchanged between `kali-cyberrange` and `srv-linux-base` traverse the `VirtualBox Host-Only Ethernet Adapter` directly at Layer 2 with **zero router hops (`ttl=64`)**, resolving MAC `08:00:27:a7:3a:d2` (`REACHABLE`) in `kali-cyberrange`'s ARP table (`ip neigh show`).

---

# LAB-00-KALI: Arquitetura Dual-Node do Cyber Range e Fronteiras de Confiança

**Idioma: Português do Brasil (PT-BR)**

**Navegação do Documento:**

* [Versão em Inglês - EN](#lab-00-kali-dual-node-cyber-range-architecture-and-trust-boundaries)
* [Versão em Português - PT-BR](#lab-00-kali-arquitetura-dual-node-do-cyber-range-e-fronteiras-de-confiança)

## 1. Evolução Arquitetural: De Servidor Único para Cyber Range Dual-Node
Enquanto o módulo `00-cyber-range` estabeleceu a fundação isolada e o servidor alvo base (`srv-linux-base`), o módulo `00-cyber-range-kali` completa a topologia operacional ao inserir um nó dedicado de segurança ofensiva e sensor de tráfego (`kali-cyberrange`) no **mesmo switch virtual isolado de Camada 2 (`192.168.56.0/24`)**. Essa arquitetura viabiliza cenários reais de ataque versus defesa, dissecação de protocolos e detecção de intrusão sem transitar pela rede física (LAN) do host.

---

## 2. Especificação da Topologia Lógica Integrada

```text
+---------------------------------------------------------------------------------------+
|                                   HOST WINDOWS 11                                     |
|                                                                                       |
|   +-----------------------+                   +-----------------------------------+   |
|   |   WSL2 (Ubuntu ZSH)   |                   |  Adaptador Host-Only VirtualBox   |   |
|   |   Plano SSH Unificado | ----------------> |  IP: 192.168.56.1/24              |   |
|   |   (id_cyberrange)     |  (Rota Estática + |  MAC: 0a:00:27:00:00:09           |   |
|   +-----------------------+   Source NAT)     +-----------------+-----------------+   |
|                                                                 |                     |
+-----------------------------------------------------------------|---------------------+
                                                                  |
             [ vSWITCH CAMADA 2 ISOLADO: 192.168.56.0/24 (LINK DIRETO TTL=64) ]
                                                                  |
                  +-----------------------------------------------+---------------+
                  |                                                               |
                  v                                                               v
+-----------------------------------------+     +-----------------------------------------+
| NÓ ALVO: srv-linux-base (Debian 12)     |     | NÓ OFENSIVO/SENSOR: kali-cyberrange     |
|                                         |     |                                         |
|  +-----------------------------------+  |     |  +-----------------------------------+  |
|  | enp0s8 (Host-Only)                |  |     |  | eth1 (Host-Only)                  |  |
|  | IP: 192.168.56.10/24              | <=======> | IP: 192.168.56.20/24              |  |
|  | MAC: 08:00:27:a7:3a:d2            |  | L2  |  | MAC: 08:00:27:82:ab:a5            |  |
|  +-----------------------------------+  | ARP |  +-----------------------------------+  |
|                                         |     |                                         |
|  +-----------------------------------+  |     |  +-----------------------------------+  |
|  | enp0s3 (Motor NAT)                |  |     |  | eth0 (Motor NAT)                  |  |
|  | IP: 10.0.2.15/24 (GW: 10.0.2.2)   |  |     |  | IP: 10.0.2.15/24 (GW: 10.0.2.2)   |  |
|  | MAC: 08:00:27:86:49:a4            |  |     |  | MAC: 08:00:27:2b:bd:7f            |  |
|  +-----------------+-----------------+  |     |  +-----------------+-----------------+  |
+--------------------|--------------------+     +--------------------|--------------------+
                     |                                               |
                     v                                               v
        [ Instância NAT Isolada VBox 1 ]                [ Instância NAT Isolada VBox 2 ]
```

---

## 3. Matriz de Especificação Multi-Nó

| Componente | Papel Técnico | Interface | IPv4 / CIDR | Endereço MAC |
| :--- | :--- | :--- | :--- | :--- |
| **Terminal Admin WSL2** | Plano de Controle Unificado (ZSH) | `eth0` | NAT Hyper-V | Dinâmico |
| **vSwitch Windows 11** | Roteador de Trânsito / Endpoint Host | Host-Only | `192.168.56.1/24` | `0a:00:27:00:00:09` |
| **`srv-linux-base`** | Servidor Alvo / Defensivo | `enp0s8` (Host-Only) | `192.168.56.10/24` | `08:00:27:a7:3a:d2` |
| **`srv-linux-base`** | Canal de Atualização Externa | `enp0s3` (NAT) | `10.0.2.15/24` | `08:00:27:86:49:a4` |
| **`kali-cyberrange`** | Nó Ofensivo e Sensor de Tráfego | `eth1` (Host-Only) | `192.168.56.20/24` | `08:00:27:82:ab:a5` |
| **`kali-cyberrange`** | Canal de Atualização de Ferramentas | `eth0` (NAT) | `10.0.2.15/24` | `08:00:27:2b:bd:7f` |

> **Nota Arquitetural sobre o Endereço `10.0.2.15/24` Repetido no NAT:** No VirtualBox, o modo `NAT` padrão instancia um motor de roteamento privado e independente para cada máquina virtual (`10.0.2.0/24`, gateway `10.0.2.2` com MAC virtual `52:54:00:12:35:00`). Por isso, ambas as VMs recebem `10.0.2.15/24` em suas respectivas placas NAT sem qualquer conflito de IP, enquanto conversam entre si exclusivamente pelo switch compartilhado `192.168.56.0/24` (Host-Only).

---

## 4. Comprovação Empírica das Fronteiras de Camada 2 vs. Camada 3

A telemetria registrada em [`commands/network-baseline.txt`](../commands/network-baseline.txt) comprova dois caminhos distintos de comunicação dentro do Cyber Range:
1. **Caminho de Gerência Inter-Hypervisores (WSL2 -> Kali = `ttl=63`):** Os pacotes originados no WSL2 atravessam a tabela de roteamento do Windows 11 (que reduz o TTL de `64` para `63` e aplica *Source NAT* como `192.168.56.1`).
2. **Caminho Direto Intra-Range (Kali `192.168.56.20` <-> Debian `192.168.56.10` = `ttl=64`):** Os pacotes trocados entre `kali-cyberrange` e `srv-linux-base` trafegam diretamente em Camada 2 pelo `VirtualBox Host-Only Ethernet Adapter` com **zero saltos de roteador (`ttl=64`)**, resolvendo o endereço físico `08:00:27:a7:3a:d2` (`REACHABLE`) na tabela ARP (`ip neigh show`) do Kali.
