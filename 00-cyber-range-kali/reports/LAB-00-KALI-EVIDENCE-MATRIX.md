# LAB-00-KALI: Technical Evidence and Competency Verification Matrix

**Language: English (EN-US)**

**Document Navigation:**

* [English Version](#lab-00-kali-technical-evidence-and-competency-verification-matrix)
* [Portuguese Version - PT-BR](#lab-00-kali-matriz-de-evidências-técnicas-e-verificação-de-competências)

## 1. Audit Framework and Traceability Standard
This matrix links the raw terminal telemetry logs (`commands/`), configuration artifacts (`configs/`), and visual operational captures (`evidence/`) of `00-cyber-range-kali` to verified engineering competencies.

---

## 2. Core Visual Evidence Registry

| Evidence ID | Target File | Execution Scope | Core Observation | Verified Competency |
| :--- | :--- | :--- | :--- | :--- |
| **E01** | `evidence/01-vm-cli-provisioning.png` | WSL2 ZSH -> Hypervisor | CLI provisioning of `kali-cyberrange` (2 vCPUs, 4096 MB RAM, 60 GB native NTFS VDI) | Hypervisor CLI Automation & Cross-Subsystem Storage Engineering |
| **E02** | `evidence/02-inter-vm-l2-connectivity.png` | WSL2 ZSH -> Kali -> Debian | Passwordless `Ed25519` SSH, `ping -c 3 192.168.56.10` (`ttl=64`), and `ip neigh show` (`08:00:27:a7:3a:d2 REACHABLE`) | Layer 2 / Layer 3 Network Integration & Cryptographic Access Control |
| **E03** | `evidence/03-golden-snapshot-kali.png` | WSL2 ZSH -> Hypervisor | `vbox snapshot "kali-cyberrange" list --details` confirming `GOLDEN_IMAGE_KALI_BASE` (`ce660ff4-...`) | Operational Resilience & Deterministic Cold Snapshot Management |

---

## 3. Telemetry and Raw Artifact Cross-Reference

| Telemetry Source | Associated Raw Log | Corroborating Observation | Security Relevance |
| :--- | :--- | :--- | :--- |
| **ISO Integrity** | [`commands/iso-sha256-validation.txt`](../commands/iso-sha256-validation.txt) | Local SHA-256 (`6dbefacc...3d2ba3`) matches upstream OffSec release | Mitigates supply-chain tampering and bit-rot |
| **Compute & Disk** | [`commands/vm-storage-validation.txt`](../commands/vm-storage-validation.txt) | 60 GB VDI placed in `C:\Users\luuca\VirtualBox VMs\` | Prevents 9P filesystem I/O stalls |
| **Link Isolation** | [`commands/installer-network-isolation.txt`](../commands/installer-network-isolation.txt) | `NIC 1` (`08:00:27:2b:bd:7f`) cable ON; `NIC 2` (`08:00:27:82:ab:a5`) cable OFF during install | Prevents installer DHCP ambiguity while keeping PCI slot order |
| **Network & ARP** | [`commands/network-baseline.txt`](../commands/network-baseline.txt) | `ttl=63` from WSL2 vs. `ttl=64` to `192.168.56.10`; persistent `/etc/network/interfaces` | Proves shared L2 Host-Only switch and single default gateway |
| **SSH & Keys** | [`commands/ssh-validation.txt`](../commands/ssh-validation.txt) | Fingerprint `SHA256:2HaNR35V...` matched; Source NAT from `192.168.56.1` logged | Confirms unified `Ed25519` administrative control plane |
| **Sockets & RAM** | [`commands/firewall-validation.txt`](../commands/firewall-validation.txt) | Only `TCP/22` listening (`preset: disabled`); RAM reduced from `957 MB` to `358 MB` | Minimizes attack surface and host memory consumption |
| **Golden Snapshot** | [`commands/snapshot-validation.txt`](../commands/snapshot-validation.txt) | Cold snapshot `GOLDEN_IMAGE_KALI_BASE` (`UUID: ce660ff4-f33a-4912-ab4c-1f6aaeafa551`) | Guarantees 1-second rollback without `.sav` bloat |

---

# LAB-00-KALI: Matriz de Evidências Técnicas e Verificação de Competências

**Idioma: Português do Brasil (PT-BR)**

**Navegação do Documento:**

* [Versão em Inglês - EN](#lab-00-kali-technical-evidence-and-competency-verification-matrix)
* [Versão em Português - PT-BR](#lab-00-kali-matriz-de-evidências-técnicas-e-verificação-de-competências)

## 1. Estrutura de Auditoria e Padrão de Rastreabilidade
Esta matriz correlaciona os logs brutos de telemetria (`commands/`), arquivos de configuração (`configs/`) e capturas visuais de operação (`evidence/`) do módulo `00-cyber-range-kali` às competências de engenharia comprovadas.

---

## 2. Registro Principal de Evidências Visuais

| ID Evidência | Arquivo Alvo | Escopo de Execução | Observação Central | Competência Verificada |
| :--- | :--- | :--- | :--- | :--- |
| **E01** | `evidence/01-vm-cli-provisioning.png` | WSL2 ZSH -> Hypervisor | Provisionamento via CLI da `kali-cyberrange` (2 vCPUs, 4096 MB RAM, VDI de 60 GB no NTFS nativo) | Automação de Hypervisor via CLI e Engenharia de Armazenamento Híbrido |
| **E02** | `evidence/02-inter-vm-l2-connectivity.png` | WSL2 ZSH -> Kali -> Debian | SSH `Ed25519` sem senha, `ping -c 3 192.168.56.10` (`ttl=64`) e `ip neigh show` (`08:00:27:a7:3a:d2 REACHABLE`) | Integração de Rede L2/L3 e Controle Criptográfico de Acesso |
| **E03** | `evidence/03-golden-snapshot-kali.png` | WSL2 ZSH -> Hypervisor | `vbox snapshot "kali-cyberrange" list --details` confirmando `GOLDEN_IMAGE_KALI_BASE` (`ce660ff4-...`) | Resiliência Operacional e Gestão Determinística de Cold Snapshots |

---

## 3. Rastreabilidade Cruzada com Logs Brutos de Telemetria

| Fonte de Telemetria | Log Bruto Associado | Observação Corroborativa | Relevância para Segurança |
| :--- | :--- | :--- | :--- |
| **Integridade da ISO** | [`commands/iso-sha256-validation.txt`](../commands/iso-sha256-validation.txt) | SHA-256 local (`6dbefacc...3d2ba3`) idêntico ao manifesto oficial OffSec | Mitiga adulteração de cadeia de suprimentos e corrupção de blocos |
| **Computação e Disco** | [`commands/vm-storage-validation.txt`](../commands/vm-storage-validation.txt) | Disco VDI de 60 GB alocado em `C:\Users\luuca\VirtualBox VMs\` | Evita travamentos de I/O no protocolo 9P do WSL2 |
| **Isolamento de Link** | [`commands/installer-network-isolation.txt`](../commands/installer-network-isolation.txt) | `NIC 1` (`08:00:27:2b:bd:7f`) cabo ON; `NIC 2` (`08:00:27:82:ab:a5`) cabo OFF na instalação | Elimina ambiguidade de DHCP no instalador mantendo ordem PCI |
| **Rede e ARP** | [`commands/network-baseline.txt`](../commands/network-baseline.txt) | `ttl=63` a partir do WSL2 vs. `ttl=64` até `192.168.56.10`; `/etc/network/interfaces` persistente | Comprova switch L2 compartilhado e rota padrão única |
| **SSH e Chaves** | [`commands/ssh-validation.txt`](../commands/ssh-validation.txt) | Fingerprint `SHA256:2HaNR35V...` validado; Source NAT `192.168.56.1` registrado | Confirma plano administrativo unificado com `Ed25519` |
| **Sockets e RAM** | [`commands/firewall-validation.txt`](../commands/firewall-validation.txt) | Apenas `TCP/22` em escuta (`preset: disabled`); RAM reduzida de `957 MB` para `358 MB` | Minimiza superfície de ataque e consumo de memória do host |
| **Golden Snapshot** | [`commands/snapshot-validation.txt`](../commands/snapshot-validation.txt) | Cold snapshot `GOLDEN_IMAGE_KALI_BASE` (`UUID: ce660ff4-f33a-4912-ab4c-1f6aaeafa551`) | Garante rollback em 1 segundo sem arquivos `.sav` desnecessários |
