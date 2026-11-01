# LAB-00-KALI: Virtual Machine Compute Profile and Hybrid Storage Architecture

**Language: English (EN-US)**

**Document Navigation:**

* [English Version](#lab-00-kali-virtual-machine-compute-profile-and-hybrid-storage-architecture)
* [Portuguese Version - PT-BR](#lab-00-kali-perfil-computacional-da-vm-e-arquitetura-híbrida-de-armazenamento)

## 1. Architectural Rationale: Cross-Subsystem Storage Separation
When operating Oracle VirtualBox (a Windows Type-2 hypervisor process) from a WSL2 Linux administrative terminal, storage placement directly determines disk I/O stability and throughput:
- **Virtual Disk (`kali-cyberrange.vdi`) on Native Windows NTFS:** Stored at `C:\Users\luuca\VirtualBox VMs\kali-cyberrange\`. Placing a read/write virtual disk inside the WSL2 virtualized `ext4` filesystem would force every guest disk operation across the 9P network file protocol (`\\wsl.localhost`), introducing latency and file-locking errors (`VERR_ACCESS_DENIED`). Native NTFS placement guarantees direct host SSD access.
- **Installation Media (`.iso`) in WSL2 Repository:** The verified read-only installer image (`00-cyber-range-kali/setup/kali-linux-2026.2-installer-amd64.iso`) remains inside the workspace structure and is mapped to SATA Port 1 via `wslpath -w`.

---

## 2. Virtual Hardware & Storage Specification Matrix

| Hardware / Storage Parameter | Configured Value | Engineering Justification |
| :--- | :--- | :--- |
| **VM Identifier** | `kali-cyberrange` | Standardized naming convention for the offensive/sensor node |
| **Guest OS Profile** | `Debian_64` (Debian 64-bit) | Matches Kali Linux 2026.2 upstream kernel architecture (`amd64`) |
| **vCPU Allocation** | 2 Cores (`--ioapic on`, `--pae on`) | Supports concurrent packet capture (`tcpdump`/`Wireshark`) and scanning |
| **Memory (RAM)** | 4096 MB (4 GB) | Prevents swap thrashing during GUI/CLI security tooling execution |
| **Display Stack** | `vmsvga` (128 MB VRAM) | Modern Linux paravirtualized display controller |
| **Hardware Clock** | `UTC` (`--rtcuseutc on`) | Ensures forensic timeline correlation with `srv-linux-base` logs |
| **Storage Controller** | `SATA Controller` (`IntelAhci`, 2 Ports) | Native AHCI command queuing for virtual SSD/HDD media |
| **SATA Port 0 (Primary Disk)** | `kali-cyberrange.vdi` (60 GB Dynamic VDI) | Thin-provisioned (`Standard`) on host NTFS (`C:\Users\luuca\VirtualBox VMs\`) |
| **SATA Port 1 (Optical Drive)** | `kali-linux-2026.2-installer-amd64.iso` | Read-only SHA-256 verified installation image |

---

## 3. Pre-Installation Dual-NIC Link State Strategy
To align `kali-cyberrange` with the `00-cyber-range` (`srv-linux-base`) network topology while preventing installer ambiguity, both Intel PRO/1000 MT Desktop (`82540EM`) network adapters are provisioned prior to first boot (`commands/installer-network-isolation.txt`):
- **NIC 1 (`eth0` — MAC `08:00:27:2b:bd:7f`):** Attached to **NAT** with virtual link enabled (`Cable connected: on`) for automated DHCP configuration during installation.
- **NIC 2 (`eth1` — MAC `08:00:27:82:ab:a5`):** Attached to **Host-Only** (`VirtualBox Host-Only Ethernet Adapter`) with virtual link temporarily disconnected (`Cable connected: off`). Keeping the PCI device present ensures deterministic kernel interface naming (`eth0` / `eth1`) from initial boot while allowing the installer to auto-select `eth0` without manual intervention.

---

# LAB-00-KALI: Perfil Computacional da VM e Arquitetura Híbrida de Armazenamento

**Idioma: Português do Brasil (PT-BR)**

**Navegação do Documento:**

* [Versão em Inglês - EN](#lab-00-kali-virtual-machine-compute-profile-and-hybrid-storage-architecture)
* [Versão em Português - PT-BR](#lab-00-kali-perfil-computacional-da-vm-e-arquitetura-híbrida-de-armazenamento)

## 1. Fundamento Arquitetural: Separação de Armazenamento Entre Subsistemas
Ao operar o Oracle VirtualBox (um processo de hypervisor Tipo 2 nativo do Windows) a partir do terminal administrativo Linux no WSL2, o posicionamento dos arquivos de armazenamento determina diretamente a estabilidade e a taxa de transferência (I/O) de disco:
- **Disco Virtual (`kali-cyberrange.vdi`) no NTFS Nativo do Windows:** Alocado em `C:\Users\luuca\VirtualBox VMs\kali-cyberrange\`. Posicionar um disco virtual de leitura/escrita dentro do sistema de arquivos `ext4` virtualizado do WSL2 forçaria cada operação de disco da VM a atravessar o protocolo de rede 9P (`\\wsl.localhost`), gerando alta latência e falhas de bloqueio de arquivo (`VERR_ACCESS_DENIED`). A alocação nativa no NTFS garante acesso direto ao SSD do host.
- **Mídia de Instalação (`.iso`) no Repositório WSL2:** A imagem de instalação somente leitura já auditada (`00-cyber-range-kali/setup/kali-linux-2026.2-installer-amd64.iso`) permanece organizada na estrutura do projeto e é mapeada na Porta SATA 1 via `wslpath -w`.

---

## 2. Matriz de Especificação de Hardware Virtual e Armazenamento

| Parâmetro de Hardware / Disco | Valor Configurado | Justificativa de Engenharia |
| :--- | :--- | :--- |
| **Identificador da VM** | `kali-cyberrange` | Nomenclatura padronizada para o nó ofensivo e sensor de rede |
| **Perfil de Sistema Convidado** | `Debian_64` (Debian 64 bits) | Compatível com a arquitetura de kernel do Kali Linux 2026.2 (`amd64`) |
| **Alocação de vCPU** | 2 Núcleos (`--ioapic on`, `--pae on`) | Suporta captura de pacotes (`tcpdump`/`Wireshark`) e varreduras simultâneas |
| **Memória Principal (RAM)** | 4096 MB (4 GB) | Evita gargalos de swap durante execução de ferramentas de análise |
| **Controlador de Vídeo** | `vmsvga` (128 MB VRAM) | Controlador gráfico paravirtualizado recomendado para kernels Linux modernos |
| **Relógio de Hardware (RTC)** | `UTC` (`--rtcuseutc on`) | Garante sincronismo de linha do tempo forense com os logs do `srv-linux-base` |
| **Controladora de Disco** | `SATA Controller` (`IntelAhci`, 2 Portas) | Suporte nativo a filas de comandos AHCI |
| **Porta SATA 0 (Disco Principal)** | `kali-cyberrange.vdi` (60 GB VDI Dinâmico) | Alocação sob demanda (`Standard`) no NTFS do host (`C:\Users\luuca\VirtualBox VMs\`) |
| **Porta SATA 1 (Drive Óptico)** | `kali-linux-2026.2-installer-amd64.iso` | Mídia de instalação somente leitura com hash SHA-256 validado |

---

## 3. Estratégia de Estado de Link Dual-NIC na Pré-Instalação
Para alinhar a `kali-cyberrange` à topologia de rede do `00-cyber-range` (`srv-linux-base`) e eliminar ambiguidades durante a execução do instalador, ambos os adaptadores Intel PRO/1000 MT Desktop (`82540EM`) são provisionados antes do primeiro boot (`commands/installer-network-isolation.txt`):
- **NIC 1 (`eth0` — MAC `08:00:27:2b:bd:7f`):** Conectada em modo **NAT** com cabo virtual ativo (`Cable connected: on`) para obtenção automática de endereço via DHCP durante a instalação.
- **NIC 2 (`eth1` — MAC `08:00:27:82:ab:a5`):** Conectada em modo **Host-Only** (`VirtualBox Host-Only Ethernet Adapter`) com o cabo virtual temporariamente desconectado (`Cable connected: off`). Manter o dispositivo PCI inserido garante a numeração determinística das interfaces no kernel (`eth0` / `eth1`) desde o primeiro boot, fazendo com que o instalador selecione automaticamente a `eth0` sem intervenção manual.
