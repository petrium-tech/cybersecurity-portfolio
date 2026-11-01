# LAB-00-KALI: Technical Troubleshooting Record and Root Cause Analysis

**Language: English (EN-US)**

**Document Navigation:**

* [English Version](#lab-00-kali-technical-troubleshooting-record-and-root-cause-analysis)
* [Portuguese Version - PT-BR](#lab-00-kali-registro-técnico-de-troubleshooting-e-análise-de-causa-raiz)

## 1. Overview and SRE Engineering Methodology
This document formalizes the operational incidents, diagnostic investigations, root causes, and validated remediations encountered during the clean-slate deployment of `00-cyber-range-kali` (`kali-cyberrange`). Every incident follows the structured sequence:

`Observation -> Hypothesis -> Investigation -> Root Cause -> Remediation -> Validation`

---

## 2. Issue Log: Detailed Technical Breakdowns

### Issue 01: Cross-Subsystem NTFS ACL Lock and Residual `.vbox` Registration Conflict
* **Severity:** Medium (Blocking clean VM creation from WSL2)
* **Subsystem:** WSL2 9P Mount (`/mnt/c/`) / Windows NTFS ACLs / VirtualBox Machine Registry
* **Occurrence Phase:** Pre-provisioning cleanup and initial `VBoxManage createvm` execution.

#### Symptom
Attempting to remove residual VM artifacts via standard POSIX `rm -rf "/mnt/c/Users/luuca/VirtualBox VMs/..."` returned `Permission denied` on `.log`, `.vdi`, and `.vbox` files, and subsequent execution of `vbox createvm --name "kali-cyberrange"` failed with:
```text
VBoxManage.exe: error: Machine settings file 'C:\Users\luuca\VirtualBox VMs\kali-cyberrange\kali-cyberrange.vbox' already exists
```

#### Root Cause
Files created by native Windows processes (`VBoxSVC.exe` / `VirtualBoxVM.exe`) inside `C:\Users\luuca\VirtualBox VMs\` inherit Windows NTFS discretionary access control lists (DACLs) and read-only attributes on snapshot volumes that cannot be unlinked through the WSL2 `/mnt/c/` DrvFs translation layer without native Windows API invocation.

#### Remediation & Validation
Invoked the native Windows storage API directly from ZSH via `powershell.exe -NoProfile -Command 'Remove-Item -Recurse -Force "C:\Users\luuca\VirtualBox VMs\kali-cyberrange"'`. Subsequent `vbox createvm` and 60 GB VDI creation completed with zero errors.

---

### Issue 02: Unintended Xfce Graphical Stack Selection (`957 MB` Idle RAM Overhead)
* **Severity:** Low / Performance Optimization
* **Subsystem:** Kali Linux Debian-Installer (`tasksel`) / `systemd` Boot Targets
* **Occurrence Phase:** First post-installation boot.

#### Symptom
Despite unchecking the top-level `... desktop environment` label during the Graphical Install software selection menu, the system booted into the `lightdm` / `Xfce` graphical login screen, consuming **`957 MB` of RAM** at idle (`commands/firewall-validation.txt`).

#### Root Cause
In the Kali Linux installer `tasksel` hierarchy, unchecking the parent `... desktop environment` heading does not automatically uncheck the nested `Xfce` child checkbox, causing `kali-desktop-xfce` and `lightdm` to be installed and `graphical.target` to be set as default.

#### Remediation & Validation
Rather than purging the Xfce binaries (which remain useful on demand for graphical tools such as Wireshark or Burp Suite), the default `systemd` boot target was reconfigured to headless CLI operation:
```bash
sudo systemctl set-default multi-user.target
sudo systemctl enable networking && sudo reboot
```
Post-reboot telemetry confirmed direct TTY boot (`multi-user.target`) and a drop in memory usage from **`957 MB` down to `358 MB`** (saving ~600 MB of RAM while keeping the GUI available on demand via `sudo systemctl start lightdm`).

---

### Issue 03: Live Snapshot IPC Stall at 90% (`VERR_SSM_CANCELLED`) and Session Lock
* **Severity:** High (Blocking Golden Snapshot completion)
* **Subsystem:** VirtualBox Saved State Manager (`SSM`) / WSL2-to-Windows IPC / `IConsole` Session Lock
* **Occurrence Phase:** Initial Golden Snapshot execution (`--live`).

#### Symptom
Executing `vbox snapshot "kali-cyberrange" take "GOLDEN_IMAGE_KALI_BASE" --live` progressed to `90%...` and stalled for over 15 minutes. Interrupting the process returned:
```text
VBoxManage.exe: error: Failed to save the machine state to 'C:\Users\luuca\VirtualBox VMs\kali-cyberrange\Snapshots\2026-11-01T19-14-52-011461400Z.sav' (VERR_SSM_CANCELLED)
```
Immediately afterward, attempting `vbox modifyvm` returned `VBOX_E_INVALID_OBJECT_STATE: The machine 'kali-cyberrange' is already locked for a session`.

#### Root Cause
1. **Saved State Manager (`SSM`) Bottleneck:** Taking a `--live` snapshot on a 4096 MB RAM VM requires pausing the guest vCPUs at 90% and writing a multi-gigabyte memory dump (`.sav`) to disk. Across the WSL2-to-Windows `VBoxManage.exe` bridge, the IPC console callback stalled while flushing the `.sav` state.
2. **Orphaned GUI Session Lock:** Even after issuing `sudo poweroff` inside the guest, the Windows `VirtualBoxVM.exe` process retained a write lock on the session object from the aborted live snapshot.

#### Remediation & Validation
1. Released the lingering session lock via `vbox controlvm "kali-cyberrange" poweroff` and confirmed `State: powered off`.
2. Ejected the installation ISO from SATA Port 1 (`--medium emptydrive`) so the snapshot would not depend on external `.iso` paths.
3. Executed a deterministic **Cold Snapshot** (offline, without `--live`). Because no volatile `.sav` RAM dump was required and the `ext4` filesystem was cleanly unmounted, the snapshot completed from `0%` to `100%` in **1 second** (`UUID: ce660ff4-f33a-4912-ab4c-1f6aaeafa551`).

---

## 3. Cross-Incident Validation Summary

| Validation Item | Expected State | Observed State | Status |
| :--- | :--- | :--- | :--- |
| Native NTFS VDI Creation | 60 GB VDI on `C:\Users\luuca\VirtualBox VMs\` | Created without ACL error | **PASS** |
| Headless Boot Target | `multi-user.target` on reboot | Confirmed (`358 MB` RAM) | **PASS** |
| Persistent Dual-NIC Boot | `eth0` (`10.0.2.15`) + `eth1` (`192.168.56.20`) | Both `UP` post-reboot | **PASS** |
| Inter-VM Layer 2 Reachability | `ttl=64` to `srv-linux-base` (`192.168.56.10`) | 0% loss, `ttl=64`, ARP `REACHABLE` | **PASS** |
| Cold Golden Snapshot | Instant `0%...100%` without `.sav` bloat | Registered (`ce660ff4-...`) | **PASS** |

---

# LAB-00-KALI: Registro Técnico de Troubleshooting e Análise de Causa Raiz

**Idioma: Português do Brasil (PT-BR)**

**Navegação do Documento:**

* [Versão em Inglês - EN](#lab-00-kali-technical-troubleshooting-record-and-root-cause-analysis)
* [Versão em Português - PT-BR](#lab-00-kali-registro-técnico-de-troubleshooting-e-análise-de-causa-raiz)

## 1. Visão Geral e Metodologia SRE
Este documento formaliza os incidentes operacionais, diagnósticos, causas-raiz e correções validadas durante a implantação do zero do módulo `00-cyber-range-kali` (`kali-cyberrange`). Cada incidente segue a sequência estruturada:

`Observação -> Hipótese -> Investigação -> Causa Raiz -> Remediação -> Validação`

---

## 2. Registro de Incidentes: Detalhamento Técnico

### Incidente 01: Bloqueio de ACL NTFS Entre Subsistemas e Conflito Residual de Arquivo `.vbox`
* **Severidade:** Média (Bloqueio da criação limpa da VM a partir do WSL2)
* **Subsistema:** Montagem 9P/DrvFs do WSL2 (`/mnt/c/`) / ACLs NTFS do Windows / Registro do VirtualBox
* **Fase de Ocorrência:** Limpeza pré-provisionamento e execução inicial do `VBoxManage createvm`.

#### Sintoma
A tentativa de remover artefatos residuais de VMs anteriores via `rm -rf "/mnt/c/Users/luuca/VirtualBox VMs/..."` no ZSH retornou `Permission denied`, e a execução subsequente de `vbox createvm --name "kali-cyberrange"` falhou com:
```text
VBoxManage.exe: error: Machine settings file 'C:\Users\luuca\VirtualBox VMs\kali-cyberrange\kali-cyberrange.vbox' already exists
```

#### Causa Raiz
Arquivos criados por processos nativos do Windows (`VBoxSVC.exe` / `VirtualBoxVM.exe`) em `C:\Users\luuca\VirtualBox VMs\` recebem listas de controle de acesso (DACLs NTFS) e atributos de proteção em snapshots que bloqueiam a exclusão direta pela camada de tradução `/mnt/c/` do WSL2 sem invocação da API nativa do Windows.

#### Remediação e Validação
Acionada a API de arquivos nativa do Windows diretamente a partir do ZSH via `powershell.exe -NoProfile -Command 'Remove-Item -Recurse -Force "C:\Users\luuca\VirtualBox VMs\kali-cyberrange"'`. Em seguida, a criação da VM e do disco VDI de 60 GB ocorreu sem nenhum erro.

---

### Incidente 02: Instalação Não Intencional da Pilha Gráfica Xfce (`957 MB` de Consumo de RAM)
* **Severidade:** Baixa / Otimização de Recursos
* **Subsistema:** Instalador Debian/Kali (`tasksel`) / Alvos de Boot do `systemd`
* **Fase de Ocorrência:** Primeiro boot pós-instalação.

#### Sintoma
Mesmo desmarcando o item pai `... desktop environment` na tela de seleção de software do instalador gráfico, o sistema inicializou na tela gráfica `lightdm` / `Xfce`, consumindo **`957 MB` de memória RAM** em estado ocioso (`commands/firewall-validation.txt`).

#### Causa Raiz
Na árvore do `tasksel` do instalador Kali, desmarcar o rótulo pai `... desktop environment` não desmarca automaticamente a sub-caixa `Xfce` logo abaixo dele, resultando na instalação do `kali-desktop-xfce` e na ativação do `graphical.target`.

#### Remediação e Validação
Em vez de purgar os pacotes gráficos (que continuam úteis sob demanda para ferramentas visuais como Wireshark ou Burp Suite), o alvo padrão de inicialização do `systemd` foi reconfigurado para modo texto (*Headless*):
```bash
sudo systemctl set-default multi-user.target
sudo systemctl enable networking && sudo reboot
```
A telemetria pós-reboot confirmou inicialização direta em modo texto (`multi-user.target`) e queda no uso de RAM de **`957 MB` para `358 MB`** (~600 MB economizados, mantendo a GUI disponível sob demanda via `sudo systemctl start lightdm`).

---

### Incidente 03: Travamento IPC aos 90% em Live Snapshot (`VERR_SSM_CANCELLED`) e Session Lock
* **Severidade:** Alta (Bloqueio da conclusão do Golden Snapshot)
* **Subsistema:** VirtualBox Saved State Manager (`SSM`) / IPC WSL2-Windows / Trava de Sessão `IConsole`
* **Fase de Ocorrência:** Execução inicial do Golden Snapshot com a flag `--live`.

#### Sintoma
O comando `vbox snapshot "kali-cyberrange" take "GOLDEN_IMAGE_KALI_BASE" --live` avançou até `90%...` e permaneceu paralisado por mais de 15 minutos. Ao interromper o processo com `Ctrl + C`, o hypervisor retornou:
```text
VBoxManage.exe: error: Failed to save the machine state to 'C:\Users\luuca\VirtualBox VMs\kali-cyberrange\Snapshots\2026-11-01T19-14-52-011461400Z.sav' (VERR_SSM_CANCELLED)
```
Logo após, o comando `vbox modifyvm` recusou a execução informando `VBOX_E_INVALID_OBJECT_STATE: The machine 'kali-cyberrange' is already locked for a session`.

#### Causa Raiz
1. **Gargalo no Saved State Manager (`SSM`):** Um snapshot `--live` em uma VM com 4096 MB de RAM exige congelar as vCPUs aos 90% e gravar um dump completo da memória RAM (`.sav`) em disco. Na comunicação entre o `VBoxManage.exe` invocado via WSL2 e o `VBoxSVC.exe` no Windows, o callback IPC travou aguardando a gravação do estado `.sav`.
2. **Trava de Sessão Residual:** Mesmo após o `sudo poweroff` no guest, o processo `VirtualBoxVM.exe` manteve a trava de sessão ativa em decorrência do snapshot ao vivo abortado.

#### Remediação e Validação
1. Liberada a trava de sessão via `vbox controlvm "kali-cyberrange" poweroff` e confirmado o estado `State: powered off`.
2. Ejetada a ISO de instalação da Porta SATA 1 (`--medium emptydrive`) para evitar dependência de caminhos externos no snapshot.
3. Executado o **Cold Snapshot** (com a VM desligada, sem `--live`). Sem necessidade de despejar 4 GB de RAM em arquivo `.sav` e com o sistema de arquivos `ext4` desmontado de forma limpa, o snapshot concluiu de `0%` a `100%` em **1 segundo** (`UUID: ce660ff4-f33a-4912-ab4c-1f6aaeafa551`).

---

## 3. Resumo de Validação Entre os Incidentes

| Item Validado | Estado Esperado | Estado Observado | Status |
| :--- | :--- | :--- | :--- |
| Criação de VDI no NTFS Nativo | Disco 60 GB em `C:\Users\luuca\VirtualBox VMs\` | Criado sem erros de ACL | **PASS** |
| Alvo de Boot Headless | `multi-user.target` após reboot | Confirmado (`358 MB` de RAM) | **PASS** |
| Persistência Dual-NIC no Boot | `eth0` (`10.0.2.15`) + `eth1` (`192.168.56.20`) | Ambas `UP` pós-reboot | **PASS** |
| Alcançabilidade Camada 2 Intra-Range | `ttl=64` até `srv-linux-base` (`192.168.56.10`) | 0% perda, `ttl=64`, ARP `REACHABLE` | **PASS** |
| Cold Golden Snapshot | Conclusão instantânea `0%...100%` sem `.sav` | Registrado (`ce660ff4-...`) | **PASS** |
