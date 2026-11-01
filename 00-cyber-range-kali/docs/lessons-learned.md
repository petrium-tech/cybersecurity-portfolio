# LAB-00-KALI: Engineering Lessons Learned and Architectural Insights

**Language: English (EN-US)**

**Document Navigation:**

* [English Version](#lab-00-kali-engineering-lessons-learned-and-architectural-insights)
* [Portuguese Version - PT-BR](#lab-00-kali-lições-aprendidas-de-engenharia-e-insights-arquiteturais)

## 1. Overview and Retrospective Purpose
This document consolidates the practical engineering lessons acquired during the end-to-end provisioning, network integration, hardening, and recovery baseline registration of `00-cyber-range-kali` (`kali-cyberrange`).

---

## 2. Core Engineering Lessons

### 2.1 Pre-Installation Layer 1 Link Control (`--cableconnected2 off`)
- **Observation:** Provisioning a Dual-NIC virtual machine with both cables active during OS installation causes the Debian/Kali installer to halt for manual primary interface selection.
- **Engineering Takeaway:** Attaching both PCI network cards prior to first boot while keeping the secondary Host-Only virtual cable unplugged (`--cableconnected2 off`) ensures deterministic kernel interface naming (`eth0` = NAT, `eth1` = Host-Only) while allowing the installer to auto-configure `eth0` via DHCP without ambiguity. Once installed, hot-plugging the virtual link (`setlinkstate2 on`) immediately activates the management plane.

### 2.2 Headless Default (`multi-user.target`) with On-Demand GUI Retention
- **Observation:** Running the Xfce desktop continuously consumed `957 MB` of RAM even when managing the node exclusively via SSH from WSL2.
- **Engineering Takeaway:** Unlike a dedicated server where GUI packages should be purged, an offensive workstation benefits from configuring `multi-user.target` as the persistent boot default (cutting idle RAM by 62.6% down to `358 MB`) while retaining desktop binaries on disk for on-demand activation (`sudo systemctl start lightdm`) when visual tools like Wireshark are needed.

### 2.3 Empirical Network Telemetry: `ttl=63` vs. `ttl=64` and ARP Latency
- **Observation:** Pinging `kali-cyberrange` (`192.168.56.20`) from WSL2 returned `ttl=63`, whereas pinging `srv-linux-base` (`192.168.56.10`) from `kali-cyberrange` returned `ttl=64`.
- **Engineering Takeaway:** IPv4 TTL and ARP tables (`ip neigh show`) provide mathematical proof of network topology. `ttl=63` proves traversal across the Windows 11 host router boundary (with Source NAT `192.168.56.1`), while `ttl=64` and MAC resolution (`08:00:27:a7:3a:d2 REACHABLE`) confirm direct Layer 2 adjacency on the `VirtualBox Host-Only Ethernet Adapter`.

### 2.4 Cold Snapshots Over Live Snapshots (`VERR_SSM_CANCELLED`)
- **Observation:** Taking a `--live` snapshot on a 4 GB RAM VM stalled at `90%` while the VirtualBox Saved State Manager (`SSM`) attempted to dump volatile memory to a `.sav` file.
- **Engineering Takeaway:** Golden baseline snapshots should always be captured as **Cold Snapshots** (with the guest cleanly powered off and optical `.iso` media detached via `--medium emptydrive`). Cold snapshots complete in under 1 second, eliminate multi-gigabyte `.sav` disk waste, and guarantee a cleanly unmounted `ext4` filesystem.

---

# LAB-00-KALI: Lições Aprendidas de Engenharia e Insights Arquiteturais

**Idioma: Português do Brasil (PT-BR)**

**Navegação do Documento:**

* [Versão em Inglês - EN](#lab-00-kali-engineering-lessons-learned-and-architectural-insights)
* [Versão em Português - PT-BR](#lab-00-kali-lições-aprendidas-de-engenharia-e-insights-arquiteturais)

## 1. Visão Geral e Propósito Retrospectivo
Este documento consolida os aprendizados práticos de engenharia obtidos durante o provisionamento completo, integração de rede, hardening e registro de snapshot do módulo `00-cyber-range-kali` (`kali-cyberrange`).

---

## 2. Principais Lições de Engenharia

### 2.1 Controle de Link Camada 1 na Pré-Instalação (`--cableconnected2 off`)
- **Observação:** Provisionar uma VM Dual-NIC com ambos os cabos virtuais conectados durante a instalação faz com que o instalador Debian/Kali interrompa o fluxo para questionar qual é a interface primária.
- **Aprendizado de Engenharia:** Conectar ambas as placas PCI antes do primeiro boot, mas mantendo o cabo virtual da interface Host-Only desconectado (`--cableconnected2 off`), garante a numeração determinística no kernel (`eth0` = NAT, `eth1` = Host-Only) e faz o instalador configurar a `eth0` via DHCP automaticamente. Concluída a instalação, o acionamento a quente do link (`setlinkstate2 on`) ativa o plano de gerência imediatamente.

### 2.2 Boot Headless por Padrão (`multi-user.target`) com GUI Sob Demanda
- **Observação:** Manter a interface gráfica Xfce ativa continuamente consumiu `957 MB` de RAM mesmo operando a máquina exclusivamente via SSH a partir do ZSH no WSL2.
- **Aprendizado de Engenharia:** Diferentemente de um servidor puro (onde pacotes gráficos devem ser purgados), em uma estação ofensiva a melhor estratégia é definir o `multi-user.target` como padrão de boot (reduzindo o uso de RAM em 62,6%, para `358 MB`), preservando os binários gráficos instalados em disco para ativação sob demanda (`sudo systemctl start lightdm`) apenas quando ferramentas visuais forem necessárias.

### 2.3 Telemetria Empírica de Rede: `ttl=63` vs. `ttl=64` e Latência ARP
- **Observação:** O comando `ping` do WSL2 para a `kali-cyberrange` (`192.168.56.20`) retornou `ttl=63`, enquanto o `ping` da `kali-cyberrange` para o `srv-linux-base` (`192.168.56.10`) retornou `ttl=64`.
- **Aprendizado de Engenharia:** O campo TTL do IPv4 e a tabela ARP (`ip neigh show`) oferecem prova matemática da topologia de rede. O `ttl=63` comprova o salto pelo roteador de trânsito no Windows 11 (com Source NAT `192.168.56.1`), ao passo que o `ttl=64` e a resolução direta do MAC `08:00:27:a7:3a:d2 REACHABLE` comprovam adjacência direta em Camada 2 no mesmo switch virtual `VirtualBox Host-Only Ethernet Adapter`.

### 2.4 Superioridade do Cold Snapshot sobre Live Snapshot (`VERR_SSM_CANCELLED`)
- **Observação:** A execução de snapshot `--live` em uma VM com 4 GB de RAM travou aos `90%` durante o despejo da memória volátil em arquivo `.sav` pelo *Saved State Manager* (`SSM`).
- **Aprendizado de Engenharia:** Snapshots de linha de base (*Golden Images*) devem ser capturados como **Cold Snapshots** (com a VM desligada de forma limpa e o drive de DVD `.iso` ejetado via `--medium emptydrive`). Snapshots a frio concluem em 1 segundo, economizam gigabytes de arquivos `.sav` no SSD e asseguram um sistema de arquivos `ext4` íntegro e desmontado.
