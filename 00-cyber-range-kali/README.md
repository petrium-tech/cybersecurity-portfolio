# LAB-00-KALI: Cyber Range Offensive & Network Sensor Node

[![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)]()
[![Platform](https://img.shields.io/badge/Platform-Kali%20Linux%202026.2-blue?style=flat-square)]()
[![Hypervisor](https://img.shields.io/badge/Hypervisor-VirtualBox%207%20%7C%20WSL2%20ZSH-orange?style=flat-square)]()

---

**Document Navigation:**

* [English Version](#lab-00-kali-cyber-range-offensive--network-sensor-node-1)
* [Portuguese Version - PT-BR](#lab-00-kali-nó-ofensivo-e-sensor-de-rede-do-cyber-range)

---

# LAB-00-KALI: Cyber Range Offensive & Network Sensor Node

**Language: English (EN-US)**

## 1. Executive Overview
`LAB-00-KALI` (`00-cyber-range-kali`) provisions and integrates the dedicated offensive security and traffic inspection node (`kali-cyberrange`) into the isolated Cyber Range environment established in [`00-cyber-range`](../00-cyber-range/). Built from scratch via CLI automation (`VBoxManage`), the node enforces SHA-256 supply-chain verification, native Windows NTFS virtual disk placement, Dual-NIC network segmentation (`10.0.2.15/24` NAT + `192.168.56.20/24` Host-Only), unified `Ed25519` SSH access from WSL2 ZSH, headless boot optimization (`358 MB` idle RAM), and direct Layer 2 adjacency (`ttl=64`) with the target server `srv-linux-base` (`192.168.56.10/24`).

---

## 2. Dual-Node Technical Architecture & Topology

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
|  enp0s8: 192.168.56.10/24 (Host-Only)   | <==> |  eth1: 192.168.56.20/24 (Host-Only)     |
|  enp0s3: 10.0.2.15/24 (NAT Egress)      | L2  |  eth0: 10.0.2.15/24 (NAT Egress)        |
+-----------------------------------------+     +-----------------------------------------+
```

---

## 3. Implemented Engineering Controls

| Domain | Control Implemented | Verification & Empirical Evidence |
| :--- | :--- | :--- |
| **Supply-Chain Integrity** | Cryptographic SHA-256 verification of `kali-linux-2026.2-installer-amd64.iso` prior to boot. | Calculated digest (`6dbefacc...3d2ba3`) matches official OffSec release manifest ([`setup/ISO-INTEGRITY.md`](setup/ISO-INTEGRITY.md)). |
| **Hybrid Storage I/O** | 60 GB dynamic VDI placed on native Windows NTFS (`C:\Users\luuca\VirtualBox VMs\`) rather than WSL2 9P mount. | Eliminates cross-subsystem file locking (`VERR_ACCESS_DENIED`) and maximizes SSD I/O ([`docs/storage-layout.md`](docs/storage-layout.md)). |
| **Dual-NIC Segmentation** | `eth0` (NAT `10.0.2.15/24`) for updates; `eth1` (Host-Only `192.168.56.20/24`) on shared switch with `srv-linux-base`. | Direct L2 reachability (`ttl=64`) and ARP resolution (`08:00:27:a7:3a:d2 REACHABLE`) to `192.168.56.10` ([`docs/configuracao-rede.md`](docs/configuracao-rede.md)). |
| **Headless Optimization** | Default boot set to `multi-user.target` while preserving Xfce binaries on disk for on-demand GUI invocation. | Idle RAM reduced by **62.6%** (from `957 MB` to `358 MB`); `TCP/22` confirmed as sole listening socket ([`docs/hardening.md`](docs/hardening.md)). |
| **Operational Resilience** | Optical ISO detached (`emptydrive`) and Cold Golden Snapshot registered (`GOLDEN_IMAGE_KALI_BASE`). | 1-second snapshot completion (`UUID: ce660ff4-f33a-4912-ab4c-1f6aaeafa551`) without `.sav` RAM dump bloat ([`commands/snapshot-validation.txt`](commands/snapshot-validation.txt)). |

---

## 4. Technical Documentation Pipeline
* **Master Technical Report:** [`docs/LAB-00-KALI-RELATORIO-TECNICO.md`](docs/LAB-00-KALI-RELATORIO-TECNICO.md)
* **Dual-Node Infrastructure Architecture:** [`docs/arquitetura.md`](docs/arquitetura.md)
* **Compute Profile & Hybrid Storage Layout:** [`docs/storage-layout.md`](docs/storage-layout.md)
* **Network Configuration & L2/L3 Telemetry:** [`docs/configuracao-rede.md`](docs/configuracao-rede.md)
* **OS Optimization & Access Hardening:** [`docs/hardening.md`](docs/hardening.md)
* **Troubleshooting & SRE Root Cause Analysis:** [`docs/troubleshooting.md`](docs/troubleshooting.md)
* **Engineering Lessons Learned:** [`docs/lessons-learned.md`](docs/lessons-learned.md)
* **ISO Cryptographic Verification:** [`setup/ISO-INTEGRITY.md`](setup/ISO-INTEGRITY.md)
* **Audit Evidence Matrix:** [`reports/LAB-00-KALI-EVIDENCE-MATRIX.md`](reports/LAB-00-KALI-EVIDENCE-MATRIX.md)

---

## 5. Module Repository Structure

```text
00-cyber-range-kali/
|-- commands/
|   |-- firewall-validation.txt
|   |-- installer-network-isolation.txt
|   |-- iso-sha256-validation.txt
|   |-- network-baseline.txt
|   |-- snapshot-validation.txt
|   |-- ssh-validation.txt
|   `-- vm-storage-validation.txt
|-- configs/
|   `-- interfaces
|-- docs/
|   |-- LAB-00-KALI-RELATORIO-TECNICO.md
|   |-- arquitetura.md
|   |-- configuracao-rede.md
|   |-- hardening.md
|   |-- lessons-learned.md
|   |-- storage-layout.md
|   `-- troubleshooting.md
|-- evidence/
|   |-- 01-vm-cli-provisioning.png
|   |-- 02-inter-vm-l2-connectivity.png
|   `-- 03-golden-snapshot-kali.png
|-- reports/
|   `-- LAB-00-KALI-EVIDENCE-MATRIX.md
|-- setup/
|   `-- ISO-INTEGRITY.md
`-- README.md
```

---

# LAB-00-KALI: Nó Ofensivo e Sensor de Rede do Cyber Range

**Idioma: Português do Brasil (PT-BR)**

## 1. Visão Executiva
O módulo `LAB-00-KALI` (`00-cyber-range-kali`) provisiona e integra o nó dedicado de segurança ofensiva e inspeção de tráfego (`kali-cyberrange`) ao ambiente isolado do Cyber Range estabelecido no [`00-cyber-range`](../00-cyber-range/). Construído do zero via automação de linha de comando (`VBoxManage`), o ativo implementa verificação criptográfica SHA-256 da mídia de instalação, armazenamento de disco virtual no NTFS nativo do Windows, segmentação Dual-NIC (`10.0.2.15/24` NAT + `192.168.56.20/24` Host-Only), acesso SSH unificado por chave `Ed25519` a partir do ZSH no WSL2, otimização de boot headless (`358 MB` de RAM em repouso) e adjacência direta em Camada 2 (`ttl=64`) com o servidor alvo `srv-linux-base` (`192.168.56.10/24`).

---

## 2. Arquitetura Técnica Dual-Node e Topologia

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
|  enp0s8: 192.168.56.10/24 (Host-Only)   | <==> |  eth1: 192.168.56.20/24 (Host-Only)     |
|  enp0s3: 10.0.2.15/24 (Saída NAT)       | L2  |  eth0: 10.0.2.15/24 (Saída NAT)         |
+-----------------------------------------+     +-----------------------------------------+
```

---

## 3. Controles de Engenharia Implementados

| Domínio | Controle Implementado | Verificação e Evidência Empírica |
| :--- | :--- | :--- |
| **Integridade de Supply-Chain** | Validação criptográfica SHA-256 da ISO `kali-linux-2026.2-installer-amd64.iso` antes do boot. | Resumo calculado (`6dbefacc...3d2ba3`) idêntico ao manifesto oficial da OffSec ([`setup/ISO-INTEGRITY.md`](setup/ISO-INTEGRITY.md)). |
| **Armazenamento Híbrido I/O** | Disco dinâmico VDI de 60 GB alocado no NTFS nativo do Windows (`C:\Users\luuca\VirtualBox VMs\`). | Elimina bloqueios de arquivo no protocolo 9P do WSL2 (`VERR_ACCESS_DENIED`) ([`docs/storage-layout.md`](docs/storage-layout.md)). |
| **Segmentação Dual-NIC** | `eth0` (NAT `10.0.2.15/24`) para atualizações; `eth1` (Host-Only `192.168.56.20/24`) no mesmo switch do Debian. | Conectividade direta Camada 2 (`ttl=64`) e resolução ARP (`08:00:27:a7:3a:d2 REACHABLE`) até `192.168.56.10` ([`docs/configuracao-rede.md`](docs/configuracao-rede.md)). |
| **Otimização Headless** | Boot padrão em `multi-user.target` preservando os binários do Xfce em disco para acionamento sob demanda. | Consumo de RAM em repouso reduzido em **62,6%** (de `957 MB` para `358 MB`); apenas `TCP/22` em escuta ([`docs/hardening.md`](docs/hardening.md)). |
| **Resiliência Operacional** | Ejeção da ISO (`emptydrive`) e registro de Cold Golden Snapshot (`GOLDEN_IMAGE_KALI_BASE`). | Conclusão em 1 segundo (`UUID: ce660ff4-f33a-4912-ab4c-1f6aaeafa551`) sem arquivos `.sav` de dump de RAM ([`commands/snapshot-validation.txt`](commands/snapshot-validation.txt)). |

---

## 4. Esteira de Documentação Técnica
* **Relatório Técnico Mestre:** [`docs/LAB-00-KALI-RELATORIO-TECNICO.md`](docs/LAB-00-KALI-RELATORIO-TECNICO.md)
* **Arquitetura Dual-Node de Infraestrutura:** [`docs/arquitetura.md`](docs/arquitetura.md)
* **Perfil Computacional e Armazenamento Híbrido:** [`docs/storage-layout.md`](docs/storage-layout.md)
* **Configuração de Rede e Telemetria L2/L3:** [`docs/configuracao-rede.md`](docs/configuracao-rede.md)
* **Otimização do Sistema e Hardening:** [`docs/hardening.md`](docs/hardening.md)
* **Troubleshooting e Análise de Causa Raiz (SRE):** [`docs/troubleshooting.md`](docs/troubleshooting.md)
* **Lições Aprendidas de Engenharia:** [`docs/lessons-learned.md`](docs/lessons-learned.md)
* **Verificação Criptográfica da ISO:** [`setup/ISO-INTEGRITY.md`](setup/ISO-INTEGRITY.md)
* **Matriz de Auditoria de Evidências:** [`reports/LAB-00-KALI-EVIDENCE-MATRIX.md`](reports/LAB-00-KALI-EVIDENCE-MATRIX.md)
