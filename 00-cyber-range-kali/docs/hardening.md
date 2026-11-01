# LAB-00-KALI: Operating System Optimization and Access Hardening Baseline

**Language: English (EN-US)**

**Document Navigation:**

* [English Version](#lab-00-kali-operating-system-optimization-and-access-hardening-baseline)
* [Portuguese Version - PT-BR](#lab-00-kali-otimização-do-sistema-operacional-e-linha-de-base-de-hardening)

## 1. Scope and Hardening Objectives
This document establishes the operating system optimization, service exposure baseline, and cryptographic access controls implemented on `kali-cyberrange` (`192.168.56.20`). Because an offensive security and network sensor node connects to experimental target segments, it must enforce strict listening-port hygiene and authenticated remote administration while preserving flexibility for graphical protocol inspection tools when required.

---

## 2. Attack Surface & Resource Optimization: Headless Default with On-Demand GUI

### Architectural Decision (`multi-user.target` vs. Complete GUI Purge)
Unlike the pure target server `srv-linux-base` (where the desktop stack was permanently purged), an offensive workstation occasionally benefits from local graphical tools (e.g., Wireshark protocol trees, Burp Suite). However, running the Xfce desktop manager (`lightdm`) continuously wastes host RAM during CLI-driven operations.
- **Persistent Default Target:** Configured to boot directly into headless text mode via `sudo systemctl set-default multi-user.target`.
- **On-Demand Graphical Invocation:** The Xfce desktop binaries remain installed on disk but dormant at boot; if a graphical session is required for a specific laboratory, it can be started on demand (`sudo systemctl start lightdm`) and stopped immediately afterward.
- **Empirical Memory Reduction (`commands/firewall-validation.txt`):**
  - **Pre-Hardening (`graphical.target` with Xfce active):** `957 MB` used RAM (`2960 MB` available).
  - **Post-Hardening (`multi-user.target` headless reboot):** **`358 MB` used RAM** (`3559 MB` available) — a **62.6% reduction in idle memory consumption** (~600 MB saved).

---

## 3. Cryptographic Administrative Hardening

### Unified Ed25519 Administrative Plane
To maintain a single administrative control plane from the WSL2 ZSH terminal across all Cyber Range nodes:
- **Algorithm & Key Identity:** Uses the 256-bit `Ed25519` asymmetric key pair (`~/.ssh/id_cyberrange`, fingerprint `SHA256:2HaNR35VenNJq1SDb7WS792bukZeNmiOxMLwD1axaQk`).
- **Explicit Identity Enforcement:** The WSL2 client configuration (`~/.ssh/config`, mode `600`) binds `Host kali-cyberrange` (`192.168.56.20`) to `IdentitiesOnly yes`, preventing SSH agent key enumeration.
- **Host Transit Source NAT Verification:** Inspection of `sshd` authentication logs (`commands/ssh-validation.txt`) confirms public-key acceptance originating from `192.168.56.1` (the Windows 11 Host-Only adapter performing Source NAT for WSL2 transit traffic).

---

## 4. Socket Inspection and Zero-Listener Default Policy

Auditing active sockets via `sudo ss -tulpn` (`commands/firewall-validation.txt`) demonstrates Kali Linux's upstream defensive service policy (`preset: disabled`):

| Protocol | Local Address | Port | Process | Security & Exposure Assessment |
| :--- | :--- | :--- | :--- | :--- |
| TCP | `0.0.0.0` / `[::]` | 22 | `sshd` | Explicitly enabled administrative listener (`Ed25519` public-key auth) |
| UDP | None | N/A | None | Zero exposed UDP listeners (`avahi-daemon` and `cupsd` disabled by default) |

Unlike standard desktop distributions, Kali Linux ships with `systemd` network service presets disabled (`preset: disabled`), ensuring that `TCP/22` (`sshd`) is the sole listening socket across all interfaces (`0.0.0.0` / `[::]`).

---

# LAB-00-KALI: Otimização do Sistema Operacional e Linha de Base de Hardening

**Idioma: Português do Brasil (PT-BR)**

**Navegação do Documento:**

* [Versão em Inglês - EN](#lab-00-kali-operating-system-optimization-and-access-hardening-baseline)
* [Versão em Português - PT-BR](#lab-00-kali-otimização-do-sistema-operacional-e-linha-de-base-de-hardening)

## 1. Escopo e Objetivos de Hardening
Este documento formaliza a otimização de recursos do sistema operacional, a linha de base de exposição de serviços e os controles criptográficos de acesso aplicados ao nó `kali-cyberrange` (`192.168.56.20`). Como uma estação de segurança ofensiva e sensor de rede conecta-se a segmentos de alvos experimentais, ela deve impor rigorosa higiene de portas em escuta e administração remota autenticada, preservando ao mesmo tempo a capacidade de acionar ferramentas gráficas de inspeção quando necessário.

---

## 2. Otimização de Recursos e Superfície: Headless por Padrão com GUI Sob Demanda

### Decisão Arquitetural (`multi-user.target` vs. Remoção Total de GUI)
Diferentemente do servidor alvo `srv-linux-base` (no qual os pacotes gráficos foram removidos permanentemente), uma estação ofensiva pode se beneficiar pontualmente de ferramentas visuais (como árvores de dissecação no Wireshark ou Burp Suite). Contudo, manter o gerenciador gráfico Xfce (`lightdm`) ativo continuamente desperdiça memória RAM do host durante operações via terminal SSH.
- **Alvo Padrão Persistente:** Configurado para inicializar diretamente em modo texto (*Headless*) via `sudo systemctl set-default multi-user.target`.
- **Acionamento Gráfico Sob Demanda:** Os binários do Xfce permanecem instalados em disco, porém inativos no boot; caso uma sessão gráfica seja necessária em um laboratório específico, ela pode ser iniciada sob demanda (`sudo systemctl start lightdm`) e encerrada logo após o uso.
- **Redução Empírica de Consumo de RAM (`commands/firewall-validation.txt`):**
  - **Pré-Hardening (`graphical.target` com Xfce ativo):** `957 MB` de RAM em uso (`2960 MB` disponíveis).
  - **Pós-Hardening (Reboot em `multi-user.target` headless):** **`358 MB` de RAM em uso** (`3559 MB` disponíveis) — uma **redução de 62,6% no consumo de memória em repouso** (~600 MB economizados).

---

## 3. Hardening Administrativo e Criptográfico

### Plano Administrativo Unificado com Ed25519
Para manter um único plano de controle administrativo a partir do terminal ZSH no WSL2 em todos os nós do Cyber Range:
- **Algoritmo e Identidade Criptográfica:** Utiliza o par de chaves assimétricas `Ed25519` de 256 bits (`~/.ssh/id_cyberrange`, fingerprint `SHA256:2HaNR35VenNJq1SDb7WS792bukZeNmiOxMLwD1axaQk`).
- **Seleção Explícita de Identidade:** O arquivo `~/.ssh/config` (modo `600`) vincula o bloco `Host kali-cyberrange` (`192.168.56.20`) à diretiva `IdentitiesOnly yes`, impedindo tentativas de autenticação com chaves alheias.
- **Verificação de Source NAT no Trânsito do Host:** A inspeção dos logs de autenticação do `sshd` (`commands/ssh-validation.txt`) comprova a aceitação da chave pública originada a partir do IP `192.168.56.1` (interface Host-Only do Windows 11 atuando em modo *Source NAT* para o tráfego proveniente do WSL2).

---

## 4. Auditoria de Sockets e Política Padrão Zero-Listener

A auditoria de sockets em escuta via `sudo ss -tulpn` (`commands/firewall-validation.txt`) evidencia a política defensiva padrão do Kali Linux (`preset: disabled`):

| Protocolo | Endereço Local | Porta | Processo | Avaliação de Segurança e Exposição |
| :--- | :--- | :--- | :--- | :--- |
| TCP | `0.0.0.0` / `[::]` | 22 | `sshd` | Listener administrativo habilitado explicitamente (autenticação `Ed25519`) |
| UDP | Nenhum | N/A | Nenhum | Zero listeners UDP expostos (`avahi-daemon` e `cupsd` desativados por padrão) |

Ao contrário de distribuições voltadas a uso geral, o Kali Linux define `preset: disabled` para serviços de rede no `systemd`, garantindo que o `TCP/22` (`sshd`) seja o único socket aberto em todas as interfaces (`0.0.0.0` / `[::]`).
