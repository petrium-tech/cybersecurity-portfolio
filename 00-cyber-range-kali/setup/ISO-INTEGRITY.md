# LAB-00-KALI: Installer Media Cryptographic Integrity Verification

**Language: English (EN-US)**

**Document Navigation:**

* [English Version](#lab-00-kali-installer-media-cryptographic-integrity-verification)
* [Portuguese Version - PT-BR](#lab-00-kali-verificação-de-integridade-criptográfica-da-mídia-de-instalação)

## 1. Security Rationale and Supply-Chain Hygiene
Before provisioning an offensive security and network sensor node within the Cyber Range, the installation media (`kali-linux-2026.2-installer-amd64.iso`) must undergo cryptographic integrity verification. Validating the 256-bit SHA-256 digest against the official Kali Linux (OffSec) release manifest mitigates two primary risks:
1. **Supply-Chain Tampering / Man-in-the-Middle (MitM):** Ensures the downloaded operating system image has not been modified or trojanized by an untrusted mirror.
2. **Transit Corruption (Bit Rot):** Guarantees that no blocks were corrupted during the 4.5 GB download or filesystem transfer, preventing silent package failures during system installation.

---

## 2. Media Specifications and Cryptographic Verification Matrix

| Parameter | Specification / Observed Value |
| :--- | :--- |
| **Artifact Filename** | `kali-linux-2026.2-installer-amd64.iso` |
| **Target Architecture** | AMD64 (`x86_64`) |
| **Distribution Release** | Kali Linux 2026.2 (Offline Installer) |
| **File Size** | 4.5 GB |
| **Hash Algorithm** | SHA-256 (FIPS 180-4 / 256-bit digest) |
| **Expected Upstream SHA-256** | `6dbefacc95e3b556c19c48e8bae39b8b505e2d3a1aba0bfb7ab62b036c3d2ba3` |
| **Calculated Local SHA-256** | `6dbefacc95e3b556c19c48e8bae39b8b505e2d3a1aba0bfb7ab62b036c3d2ba3` |
| **Raw Telemetry Log** | [`commands/iso-sha256-validation.txt`](../commands/iso-sha256-validation.txt) |
| **Verification Status** | **VERIFIED (100% Match)** |

---

## 3. Repository Storage Policy
In accordance with the repository [`.gitignore`](../../.gitignore) policy (`*.iso`), the raw 4.5 GB ISO binary remains untracked by Git to prevent repository bloat, while this verification record and the raw telemetry transcript (`commands/iso-sha256-validation.txt`) are version-controlled as auditable evidence.

---

# LAB-00-KALI: Verificação de Integridade Criptográfica da Mídia de Instalação

**Idioma: Português do Brasil (PT-BR)**

**Navegação do Documento:**

* [Versão em Inglês - EN](#lab-00-kali-installer-media-cryptographic-integrity-verification)
* [Versão em Português - PT-BR](#lab-00-kali-verificação-de-integridade-criptográfica-da-mídia-de-instalação)

## 1. Fundamento de Segurança e Higiene de Cadeia de Suprimentos
Antes de provisionar um nó de segurança ofensiva e sensor de rede no Cyber Range, a mídia de instalação (`kali-linux-2026.2-installer-amd64.iso`) deve passar por verificação de integridade criptográfica. A validação do resumo criptográfico SHA-256 (256 bits) contra o manifesto oficial de lançamento do Kali Linux (OffSec) mitiga dois riscos principais:
1. **Adulteração na Cadeia de Suprimentos (Supply-Chain / MitM):** Garante que a imagem do sistema operacional não foi alterada ou contaminada por um espelho (mirror) malicioso.
2. **Corrupção de Dados em Trânsito (Bit Rot):** Assegura que nenhum bloco dos 4.5 GB sofreu corrupção durante o download ou movimentação no disco, evitando falhas silenciosas de pacotes durante a instalação.

---

## 2. Especificações da Mídia e Matriz de Verificação Criptográfica

| Parâmetro | Especificação / Valor Observado |
| :--- | :--- |
| **Nome do Artefato** | `kali-linux-2026.2-installer-amd64.iso` |
| **Arquitetura Alvo** | AMD64 (`x86_64`) |
| **Versão da Distribuição** | Kali Linux 2026.2 (Instalador Completo) |
| **Tamanho do Arquivo** | 4.5 GB |
| **Algoritmo de Hash** | SHA-256 (FIPS 180-4 / Resumo de 256 bits) |
| **SHA-256 Oficial Esperado** | `6dbefacc95e3b556c19c48e8bae39b8b505e2d3a1aba0bfb7ab62b036c3d2ba3` |
| **SHA-256 Calculado Localmente** | `6dbefacc95e3b556c19c48e8bae39b8b505e2d3a1aba0bfb7ab62b036c3d2ba3` |
| **Log Bruto de Telemetria** | [`commands/iso-sha256-validation.txt`](../commands/iso-sha256-validation.txt) |
| **Status da Verificação** | **VERIFICADO (Correspondência Exata)** |

---

## 3. Política de Armazenamento no Repositório
Em conformidade com a política do [`.gitignore`](../../.gitignore) do projeto (`*.iso`), o arquivo binário de 4.5 GB da ISO permanece ignorado pelo Git para não inflar o repositório, enquanto este documento de verificação e o log bruto de telemetria (`commands/iso-sha256-validation.txt`) são versionados como evidência auditável.
