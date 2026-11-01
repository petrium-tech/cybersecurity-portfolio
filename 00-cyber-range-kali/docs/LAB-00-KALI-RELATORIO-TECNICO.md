# LAB-00-KALI: Offensive Security & Network Sensor Node Deployment

**Language: English (EN-US)**

**Document Navigation:**

* [English Version](#lab-00-kali-offensive-security--network-sensor-node-deployment)
* [Portuguese Version - PT-BR](#lab-00-kali-implantação-do-nó-ofensivo-e-sensor-de-rede)

## 1. Laboratory Identification
* **Category:** Cybersecurity Infrastructure / Offensive Engineering / Network Telemetry
* **Objective:** Provisioning, hardening, and Dual-NIC integration of a dedicated Kali Linux node (`kali-cyberrange`) into the isolated Cyber Range management and experimentation segment (`192.168.56.0/24`).
* **Environment:** Windows 11 Host, WSL2 (Ubuntu ZSH), Oracle VirtualBox 7, Kali Linux 2026.2 (`amd64` Headless Default).
* **Peer Target System:** `srv-linux-base` (`192.168.56.10/24` — Debian 12 Minimal from `00-cyber-range`).
* **Status:** Completed
* **Completion Date:** 2026-11-01
* **Version:** 1.0

---

## 2. Executive Summary
`LAB-00-KALI` (`00-cyber-range-kali`) transforms the single-server foundation of `00-cyber-range` into a functional Dual-Node Cyber Range. Prior to provisioning, the official Kali Linux 2026.2 installer image (`4.5 GB`) underwent SHA-256 cryptographic verification (`6dbefacc...3d2ba3`). To eliminate cross-subsystem 9P file-locking bottlenecks, the 60 GB dynamic VDI disk (`kali-cyberrange.vdi`) was provisioned directly on the native Windows NTFS filesystem (`C:\Users\luuca\VirtualBox VMs\kali-cyberrange\`).

The node was architected with two network interfaces (`Intel PRO/1000 MT Desktop 82540EM`): `eth0` in NAT mode (`10.0.2.15/24`) for outbound tool updates, and `eth1` in Host-Only mode (`192.168.56.20/24`) connected to the shared `VirtualBox Host-Only Ethernet Adapter`. Administrative control was unified with `srv-linux-base` through passwordless `Ed25519` public-key authentication from the WSL2 ZSH terminal. Finally, configuring `multi-user.target` as the default boot target reduced idle RAM consumption by **62.6%** (from `957 MB` to `358 MB`), and a clean offline Golden Snapshot (`GOLDEN_IMAGE_KALI_BASE`, `UUID: ce660ff4-f33a-4912-ab4c-1f6aaeafa551`) was registered.

---

## 3. Technical Validation and Evidence Record

### Evidence 01: CLI-Driven Hypervisor Provisioning and Native Storage Allocation
* **Attachment:** `evidence/01-vm-cli-provisioning.png` (and `commands/vm-storage-validation.txt`)
* **What it proves:** Full CLI-driven VM creation (`VBoxManage`), 2 vCPU / 4096 MB RAM allocation, UTC hardware clock synchronization, and 60 GB VDI creation on native Windows storage.

### Evidence 02: Dual-NIC Persistence, Ed25519 SSH, and Inter-VM Layer 2 Reachability
* **Attachment:** `evidence/02-inter-vm-l2-connectivity.png` (and `commands/network-baseline.txt`)
* **What it proves:** Passwordless `Ed25519` SSH execution from WSL2 ZSH, persistent `eth1` (`192.168.56.20/24`) configuration across reboot, `ttl=64` direct Layer 2 ICMP reachability to `srv-linux-base` (`192.168.56.10`), and ARP resolution of MAC `08:00:27:a7:3a:d2`.

### Evidence 03: Headless RAM Optimization and Cold Golden Snapshot
* **Attachment:** `evidence/03-golden-snapshot-kali.png` (and `commands/snapshot-validation.txt`)
* **What it proves:** Memory footprint reduction from `957 MB` to `358 MB` via `multi-user.target`, optical ISO ejection, and registration of `GOLDEN_IMAGE_KALI_BASE` (`UUID: ce660ff4-f33a-4912-ab4c-1f6aaeafa551`).

---

## 4. Next Steps
With both `srv-linux-base` (`192.168.56.10`) and `kali-cyberrange` (`192.168.56.20`) operational and backed by Golden Snapshots on the shared `192.168.56.0/24` virtual switch, the portfolio is ready to begin **`LAB-01: Network Traffic Analysis & Protocol Dissection`**.

---

# LAB-00-KALI: Implantação do Nó Ofensivo e Sensor de Rede

**Idioma: Português do Brasil (PT-BR)**

**Navegação do Documento:**

* [Versão em Inglês - EN](#lab-00-kali-offensive-security--network-sensor-node-deployment)
* [Versão em Português - PT-BR](#lab-00-kali-implantação-do-nó-ofensivo-e-sensor-de-rede)

## 1. Identificação do Laboratório
* **Categoria:** Infraestrutura de Cibersegurança / Engenharia Ofensiva / Telemetria de Rede
* **Objetivo:** Provisionamento, hardening e integração Dual-NIC de um nó dedicado Kali Linux (`kali-cyberrange`) no segmento isolado de gerência e experimentação do Cyber Range (`192.168.56.0/24`).
* **Ambiente:** Host Windows 11, WSL2 (Ubuntu ZSH), Oracle VirtualBox 7, Kali Linux 2026.2 (`amd64` Headless por Padrão).
* **Sistema Alvo Par:** `srv-linux-base` (`192.168.56.10/24` — Debian 12 Minimal do `00-cyber-range`).
* **Status:** Concluído
* **Data da Conclusão:** 01/11/2026
* **Versão:** 1.0

---

## 2. Sumário Executivo
O módulo `LAB-00-KALI` (`00-cyber-range-kali`) expande a fundação do `00-cyber-range` para uma arquitetura completa de Cyber Range com dois nós (Atacante/Sensor e Defensor/Alvo). Antes do provisionamento, a imagem oficial do Kali Linux 2026.2 (`4.5 GB`) teve sua integridade criptográfica validada via SHA-256 (`6dbefacc...3d2ba3`). Para eliminar gargalos de I/O e travas do protocolo 9P entre WSL2 e Windows, o disco dinâmico VDI de 60 GB (`kali-cyberrange.vdi`) foi alocado diretamente no sistema NTFS nativo do Windows (`C:\Users\luuca\VirtualBox VMs\kali-cyberrange\`).

A máquina foi estruturada com duas interfaces de rede (`Intel PRO/1000 MT Desktop 82540EM`): `eth0` em modo NAT (`10.0.2.15/24`) para atualizações externas e `eth1` em modo Host-Only (`192.168.56.20/24`) conectada ao mesmo switch virtual `VirtualBox Host-Only Ethernet Adapter` do servidor Debian. O plano administrativo foi unificado por chave assimétrica `Ed25519` a partir do ZSH no WSL2. Por fim, a configuração do `multi-user.target` como padrão de boot reduziu o consumo de RAM em **62,6%** (de `957 MB` para `358 MB`), consolidada pelo Cold Snapshot `GOLDEN_IMAGE_KALI_BASE` (`UUID: ce660ff4-f33a-4912-ab4c-1f6aaeafa551`).

---

## 3. Validação Técnica e Registro de Evidências

### Evidência 01: Provisionamento da VM via CLI e Alocação de Armazenamento Nativo
* **Anexo:** `evidence/01-vm-cli-provisioning.png` (e `commands/vm-storage-validation.txt`)
* **O que comprova:** Criação integral da VM via linha de comando (`VBoxManage`), alocação de 2 vCPUs / 4096 MB RAM, relógio em UTC e criação do disco VDI de 60 GB no armazenamento nativo do Windows.

### Evidência 02: Persistência Dual-NIC, SSH Ed25519 e Alcançabilidade Camada 2 Intra-Range
* **Anexo:** `evidence/02-inter-vm-l2-connectivity.png` (e `commands/network-baseline.txt`)
* **O que comprova:** Autenticação SSH `Ed25519` sem senha a partir do ZSH no WSL2, persistência da `eth1` (`192.168.56.20/24`) pós-reboot, conectividade direta em Camada 2 (`ttl=64`) com o `srv-linux-base` (`192.168.56.10`) e resolução ARP do MAC `08:00:27:a7:3a:d2`.

### Evidência 03: Otimização de RAM em Modo Headless e Cold Golden Snapshot
* **Anexo:** `evidence/03-golden-snapshot-kali.png` (e `commands/snapshot-validation.txt`)
* **O que comprova:** Redução do uso de memória de `957 MB` para `358 MB` via `multi-user.target`, ejeção da ISO de instalação e registro do snapshot `GOLDEN_IMAGE_KALI_BASE` (`UUID: ce660ff4-f33a-4912-ab4c-1f6aaeafa551`).

---

## 4. Próximos Passos
Com `srv-linux-base` (`192.168.56.10`) e `kali-cyberrange` (`192.168.56.20`) operacionais e protegidos por Golden Snapshots no mesmo switch virtual `192.168.56.0/24`, o portfólio avança para o **`LAB-01: Análise de Tráfego de Rede e Dissecação de Protocolos`**.
