# RTX 3060 Ti PNY 8GB GDDR6 — Windows GPU UNLOCK (Fork PT-BR)

**English** | [한국어](README.ko.md)

Contributor tooling: [entry-point inventory and cleanup proposal](docs/ENTRYPOINT-PLAN.en.md).

Experimental UEFI GPU unlock and direct Windows handoff, expanded through
community contributions.

---

## Documentação técnica — Fork PNY GeForce RTX 3060 Ti 8GB GDDR6 (`10de:2486`)

| Identificação | Valor |
| :--- | :--- |
| Placa-alvo | PNY GeForce RTX 3060 Ti 8GB GDDR6 |
| IDs PCI | `10de:2486` (device), `196e:1373` (subsystem), GPU GA104 |
| Memória / TDP | 8 GiB (`0x2000` MiB) / 200 W |
| VBIOS / nvgop | `94.04.38.80.11` / `60009` (`d045cee2…`) |
| Perfil local | `LOCAL-248610de-1373196e-ca2745e4` (PROM `ca2745e4…`) |
| Plataforma de referência | ASUS TUF B450M-PRO GAMING (BIOS 3802), Ryzen 7 5700X, Windows 11 build 26300, driver 621.47 |
| Branch | `pny-2486-probe` |

> **Escopo:** fork local/experimental, **não revisado upstream** e testado somente
> nesta placa/PC. O unlock é **volátil** (reaplicado a cada boot frio). Evidência
> de hardware atual: **1 boot frio validado** (2026-12-24 21:23:44) e uma medição
> exploratória de GEMM em sessão desbloqueada. Repetição de boots, baseline stock
> e teste de fallback em hardware estão pendentes (ver § 6).

### 1. Arquitetura do boot

```mermaid
flowchart LR
    A["Ligação (boot frio)"] --> B["BIOS: Boot Option #1 = UEFI USB DISK 2.0"]
    B --> C["Wrapper BOOTX64.EFI (USB)"]
    C --> W["Espera de 5 s (Esc cancela) + checagem de cold state"]
    W --> D{"VerifyLocalAssets()<br/>5 assets: tamanho + SHA-256"}
    D -->|falha| S["Aviso na tela + inicia Windows<br/>sem driver_release e sem unlock"]
    D -->|5/5 OK| E["Fecha Root do volume<br/>wrapper fica somente leitura"]
    E --> F["Libera console/GOP e inicia o filho<br/>UNLOCK-HEADLESS.EFI"]
    F --> G["GuIoOpen(): log bufferizado em RAM<br/>256 KB; nenhuma escrita no stick"]
    G --> H["PROM + cold state + GuLoadAssets()<br/>5 assets lidos e verificados em RAM"]
    H --> I["GuLogCommit(): cria AUTO000000/REPORT.TXT"]
    I --> J["FWSEC + FLR + release do driver<br/>transaction result=0, fault=0, FLR=1"]
    J --> K["Windows Boot Manager no SSD interno"]
    K --> L["Windows com Tensor Cores desbloqueados<br/>SS0=0x88888888, SS1=0x8 (pós-FLR)"]
```

**Cadeia de build:** `build-usb.ps1 -HardwareProfile local` compila o wrapper com
`-DGU_LOCAL_NO_HLS_LOG` e o filho com `-DGU_LOCAL_DEFER_LOG`. O perfil local é
gerado por `make-profile.py` a partir da PROM/capturas read-only e admitido por
`proven.json` + `gpu-family.h`. O staging (`stage-usb.ps1`) copia wrapper, filho
e os 5 assets para um stick **MBR + partição primária ativa FAT32**.

### 2. Mudanças técnicas deste fork

| Componente | Arquivos | Mudança | Motivo | Trade-off conhecido |
| :--- | :--- | :--- | :--- | :--- |
| Envelope do perfil | `research/profile/proven.json`, `internal-boot/boot/probe.c`, `internal-boot/unlock/gpu-family.h` | Admite `0x248610de` (GA104, `0x2000` MiB, nvgop `60009`/`d045cee2…`) no envelope local e no probe read-only | A PNY 3060 Ti não estava no envelope comprovado | Baseado em capturas read-only de 1 placa; não revisado upstream |
| Wrapper | `internal-boot/boot/handoff.c` | `GU_LOCAL_NO_HLS_LOG`: não cria/escreve `HLS*.TXT`; `VerifyLocalAssets()` valida tamanho + SHA-256 dos 5 assets antes do release; fecha `Root` antes do handoff; `CloseBootFiles()` tolera Root/Log ausentes; captura de grafo desativada no build local | Escritas UEFI/FAT32 cedo demais corrompiam o stick neste firmware | Hashes dos assets fixos no C (duplicam o manifesto); assets são lidos duas vezes (wrapper e filho) |
| Filho | `internal-boot/unlock/app_io.c`, `app_io.h`, `app.c`, `build.ps1` | `GU_LOCAL_DEFER_LOG`: log em buffer estático de 256 KB; `GuLogCommit()` só cria `AUTO000000\REPORT.TXT` após `GuLoadAssets()`; `GuLogReady()` constante `TRUE`; `GuIoClose()` ignora erro de close | Elimina qualquer escrita no stick antes dos assets estarem em RAM | Log trunca em 256 KB sem aviso; falha de escrita pós-commit é silenciosa; caminhos `GU_LOCAL_*` sem teste de host dedicado |
| Build / staging | `research/headless/build-usb.ps1`, `stage-usb.ps1` | Switch `-LocalDeferLog` só no perfil `local`; validação de hashes no staging; `chkdsk` limpo; `mountvol I: /p` após `Write-VolumeCache` | Impede que o Windows (indexador/`IndexerVolumeGuid`) grave no stick | Stick fica oculto no Explorer; para atualizar é preciso remontar com `diskpart assign letter=I` (elevado) |
| Benchmark | `benchmark/compute-benchmark-3060ti.cu` | Alvo RTX 3060 Ti do benchmark de 4 modos (FP32, FP16, BF16, TF32), mesmo protocolo do alvo 3070 Ti | Medir o ganho real de Tensor Cores | Requer CUDA Toolkit + VS Build Tools; GPU dedicada para números estáveis |

### 3. Engenharia de teste

```mermaid
flowchart LR
    subgraph L0["Camada 0 — build e integridade"]
        A0["test-profile.ps1<br/>22 jobs de host (mock/replay, sem GPU)"] --> A1["test-results.json<br/>AllPassed=true + TreeSha256"]
        A1 --> A2["build-usb.ps1<br/>valida hash da árvore; compila wrapper + filho"]
        A2 --> A3["usb-manifest.json<br/>SHA-256 de wrapper/filho/perfil"]
    end
    subgraph L1["Camada 1 — implantação no stick"]
        B0["stage-usb.ps1<br/>MBR + partição ativa FAT32"] --> B1["match=True<br/>wrapper, filho e 5 assets"]
        B1 --> B2["chkdsk limpo<br/>Write-VolumeCache + mountvol I: /p"]
    end
    subgraph L2["Camada 2 — preflight no boot"]
        C0{"VerifyLocalAssets()<br/>5/5 tamanho + SHA-256"}
        C0 -->|falha| C1["Fallback seguro<br/>Windows sem release; attempted=0"]
        C0 -->|5/5 OK| C2["Root fechado; filho liberado<br/>sem escrita HLS"]
    end
    subgraph L3["Camada 3 — transação no hardware"]
        D0["PROM + cold state + assets em RAM"] --> D1["GuLogCommit()<br/>REPORT.TXT após assets"]
        D1 --> D2["FWSEC + FLR + release<br/>transaction result=0, fault=0, FLR=1"]
    end
    subgraph L4["Camada 4 — verificação pós-boot"]
        E0["REPORT.TXT<br/>FINAL status=0 attempted=1 clean=1"] --> E1["Windows: driver 621.47 OK<br/>nvidia-smi respondendo"]
        E1 --> E2["compute-benchmark-3060ti.exe<br/>FP32 / FP16 / BF16 / TF32 + referência"]
    end
    A3 --> B0
    B2 --> C0
    C2 --> D0
    D2 --> E0
```

| Camada | O que cobre | O que não cobre | Evidência atual |
| :--- | :--- | :--- | :--- |
| 0 — Host | 22 jobs de perfil/transação/replay com fixtures reais da PROM e assets; bloqueio de fontes fora do envelope | Caminhos `GU_LOCAL_NO_HLS_LOG` / `GU_LOCAL_DEFER_LOG` (sem job dedicado); hardware real | `AllPassed=true`, 22/22 jobs; `TreeSha256=3f71ac0d…` |
| 0 — Build | Hash da árvore contra evidência de teste; manifesto com SHA-256 dos binários | Build reprodutível bit a bit em outra máquina | Wrapper `42496 B` `32aad331…`; filho `69120 B` `957c0302…` |
| 1 — Staging | Cópia e verificação de wrapper, filho e 5 assets; `chkdsk`; cache descarregado; volume desmontado | Integridade após uso prolongado do stick | `match=True`; `chkdsk` limpo; `mountvol I: /p` aplicado |
| 2 — Preflight | 5 assets presentes, tamanho e SHA-256 corretos antes de qualquer release | Teste de falha real (asset corrompido) em hardware | `REPORT.TXT`: `CHECK stage=assets status=0`; 5 linhas `asset verified` |
| 3 — Transação | FWSEC, FLR, release, seletores finais, estado limpo | Estresse térmico; múltiplos boots | [`AUTO000000-REPORT.txt`](evidence/rtx3060ti-pny-local/AUTO000000-REPORT.txt): `transaction result=0 containment=0 started=1 quiesced=1 fault=0 ... FLR=1`; `FINAL status=0 stage=transaction attempted=1 driver_release=0 clean=1` |
| 4 — Pós-boot | Driver OK, `nvidia-smi`, throughput FP16/BF16/TF32/FP32 com checagem de referência | Baseline stock e repetição (a executar) | Driver 621.47; `nvidia-smi` ok; benchmark ver § 4 |

**Comandos de teste e build:**

```powershell
# Testes de host (obrigatórios antes de qualquer build; geram test-results.json)
.\research\profile\test-profile.ps1 -Assets .\assets -Clang '<caminho-para-clang.exe>' -Python '<caminho-para-python.exe>'

# Build do wrapper + filho para o perfil local (usar o GUID do ESP do Windows atual)
.\research\headless\build-usb.ps1 -WindowsEspGuid '<GUID-DO-ESP-DO-WINDOWS>' -HardwareProfile local -Clang '<caminho-para-clang.exe>' -LldLink '<caminho-para-lld-link.exe>' -Python '<caminho-para-python.exe>'

# Benchmark RTX 3060 Ti (CUDA Toolkit + VS Build Tools; rodar sem outra carga na GPU)
cmd /c 'call "C:\Program Files (x86)\Microsoft Visual Studio\18\BuildTools\VC\Auxiliary\Build\vcvars64.bat" >nul && "C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.2\bin\nvcc.exe" -O2 -arch=sm_86 -L"C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.2\lib\x64" -o benchmark\build\compute-benchmark-3060ti.exe benchmark\compute-benchmark-3060ti.cu -lcublas'
.\benchmark\build\compute-benchmark-3060ti.exe
```

### 4. Medição de desempenho (sessão desbloqueada)

Benchmark `compute-benchmark-3060ti.exe` (4096×4096, entradas `ones`, 2 s de warmup,
30 amostras, mediana, referência matemática conferida), executado na sessão
desbloqueada de 2026-12-24 21:23:44 (driver 621.47, CUDA runtime 13050, cuBLAS 130400):

| Modo | Mediana (ms) | TFLOPS |
| :--- | ---: | ---: |
| `fp32_pedantic` | 14,676864 | 9,36 |
| `fp16_tensor_fp32_accumulate` | 2,224096 | **61,80** |
| `bf16_tensor_fp32_accumulate` | 2,607616 | 52,71 |
| `tf32_tensor_fp32_accumulate` | 4,487664 | 30,63 |

> **Condições e ressalvas:** execução única salva em
> [`evidence/rtx3060ti-pny-local/benchmark-unlocked-run1.json`](evidence/rtx3060ti-pny-local/benchmark-unlocked-run1.json).
> A GPU estava compartilhada com processos locais (ex.: `basalt.exe`); execuções
> seguintes sofreram contenção e não foram usadas como evidência. **O baseline stock
> (boot normal, sem o stick) ainda não foi medido**, e o número desbloqueado precisa
> ser repetido com a GPU exclusiva. O script da utility usa um baseline fixo de
> ~55 TFLOPS para estimar uplift, mas esse valor não é específico da 3060 Ti
> (38 SMs); o critério de aceite é o uplift real stock × desbloqueado no mesmo
> benchmark. O `VerifyTensor` da utility usa limiar fixo de 85 TFLOPS para nomes
> sem "3070"; numa 3060 Ti ele pode rotular `LOCKED/THROTTLED` mesmo com o unlock
> ativo.

### 5. Como usar

**Pré-requisitos:** Windows 11, Secure Boot desligado, BitLocker de `C:` desligado,
pen drive USB (FAT32, MBR, partição primária ativa), LLVM/Clang + `lld-link`,
Python 3.12, CUDA Toolkit + VS Build Tools (benchmark) e os 5 assets em `assets/`.

```powershell
# 1) Testes de host (ver § 3)
# 2) Build local (ver § 3)
# 3) Preparar o stick (ex.: I:) — MBR, partição primária ativa, FAT32:
#    diskpart: clean / create partition primary / active / format fs=fat32 quick label=GPUUNLOCK / assign letter=I
.\research\headless\stage-usb.ps1 -Drive I -Assets .\assets
# 4) Conferir hashes, chkdsk, descarregar cache e (elevado) proteger o stick:
mountvol I: /p
```

**BIOS (ASUS TUF B450M-PRO GAMING, 3802):** `Del` → `F7` (Advanced) → **Boot** →
**Boot Option Priorities**: `#1 = UEFI: USB DISK 2.0, Partition 1`;
`#2 = Windows Boot Manager`; salvar com `F10`.

**Rotina diária**
1. Stick conectado (não aparece no Explorer por causa do `mountvol /p` — não formatar).
2. Desligar completo (`Shift` + Desligar) e ligar; não pressionar teclas.
3. Janela de 5 s (`Esc` cancela) → preflight → tela preta durante release/FLR → unlock → Windows.
4. Verificação: remontar o stick só para leitura (elevado: `diskpart` → `assign letter=I`),
   copiar `RTX3090-UNLOCK\AUTO*\REPORT.TXT` e rodar `mountvol I: /p` de novo; no Windows,
   `nvidia-smi` + benchmark.
5. **Falhas:** preflight divergente → aviso e Windows sem release (regravar o stick).
   Travou após a tela preta → segurar o power, bootar o Windows direto (F8 ou sem o stick);
   **nunca repetir o unlock na mesma sessão de energia**.

### 6. Riscos e limitações técnicas

| Risco / limitação | Impacto | Mitigação / status |
| :--- | :--- | :--- |
| Causa raiz da corrupção FAT32 não fechada | O workaround pode falhar em outro stick, BIOS ou carga de escrita | Evidência atual: 5 falhas antes dos workarounds; sucesso com wrapper somente leitura + log diferido + `mountvol /p`. Testar outro stick é o próximo passo |
| Unlock volátil | Reaplicar a cada boot frio; sem suporte a warm reboot/sono | Aceito por design; BIOS com stick em #1 e desligamento completo |
| 1 único boot bem-sucedido | Confiabilidade desconhecida | Pendente: 10+ boots frios consecutivos com verificação de hashes/`chkdsk` |
| Baseline stock não medido | Ganho real desconhecido | Pendente: boot normal sem o stick + `compute-benchmark-3060ti.exe` |
| Fallback não testado em hardware | Falha no preflight pode não se comportar como esperado | Pendente: corromper 1 asset de propósito no stick e confirmar `attempted=0` + Windows |
| `GU_LOCAL_*` sem teste de host dedicado | Regressão silenciosa ao rebasear | Os 22/22 jobs cobrem o upstream; adicionar jobs locais é dívida técnica |
| Hashes hardcoded + dupla leitura dos assets | Divergência com o manifesto; boot mais lento (~84 MB lidos 2×) | Gerar hashes do manifesto no build e unificar verificação |
| Sem flash de vBIOS / boot interno | Stick obrigatório em todo boot | Fora de escopo; rota de partição FAT32 interna dedicada não implementada |
| Fork não revisado upstream | Suporte e compatibilidade limitados a esta placa | Manter experimental; documentar como pesquisa reproduzível |

### 7. Roadmap técnico

1. **Validação em hardware:** baseline stock + 3 execuções limpas do benchmark (GPU exclusiva) + 10 boots frios com verificação + teste de fallback com asset corrompido.
2. **Testes:** jobs de host para `GU_LOCAL_NO_HLS_LOG` e `GU_LOCAL_DEFER_LOG` (preflight, commit, truncamento).
3. **Código:** gerar hashes dos assets do manifesto no build; eliminar dupla leitura; log com aviso de truncamento; modo “sem escrita em sucesso”.
4. **Investigação:** testar outro pen drive e isolar a causa raiz da corrupção FAT32.
5. **Exploração:** boot interno em partição FAT32 dedicada (sem stick), como experimento separado.
6. **Upstream (opcional):** PR apenas com perfil + testes + documentação, sem workarounds específicos de firmware.

---

## Documento do Produto (PO)

### Visão do produto

Permitir que uma **PNY GeForce RTX 3060 Ti 8GB GDDR6** (`10de:2486`) execute cargas de
Tensor Core em taxa plena no Windows 11 com **um único boot frio automático e seguro**,
sem intervenção manual e sem corromper o pen drive de boot.

**Problema:** o upstream Windows-GPU-UNLOCK não tinha o perfil desta placa
(`10de:2486`, GA104, 8 GiB) no envelope comprovado, o boot dependia de seleção manual
via `F8`, e neste PC (ASUS TUF B450M-PRO GAMING, BIOS 3802) escritas UEFI/Windows na
FAT32 do stick corrompiam os assets e geravam telas pretas (`stage=assets`, `attempted=0`).

**Proposta de valor:** (a) **desempenho** — remover o limitador de Tensor Cores para
cargas FP16/BF16/TF32; (b) **confiabilidade operacional** — boot automático, preflight
com hash, fallback seguro e diagnóstico auditável em `REPORT.TXT`.

### Personas e valor

| Persona | Dor | Valor entregue |
| :--- | :--- | :--- |
| Pesquisador / usuário avançado (este PC) | Precisa de Tensor Cores no Windows e perde tempo com F8 e boots que travam | Boot automático pelo stick; unlock em um boot frio; fallback seguro; evidência em `REPORT.TXT` |
| Contribuidor do projeto | Perfil novo fora do envelope; falhas de FAT32 sem diagnóstico | Perfil local versionado, workarounds isolados por `#ifdef`, benchmark de 3060 Ti, documentação técnica reproduzível |

### Escopo

- **Entregue:** perfil local `LOCAL-248610de-1373196e-ca2745e4`; wrapper somente leitura com preflight dos 5 assets; filho com log diferido em RAM; staging MBR/FAT32 ativa + `mountvol /p`; benchmark de 4 modos para 3060 Ti; documentação técnica + PO.
- **Fora do escopo:** flash de vBIOS; persistência entre desligamentos; warm reboot/sono; outras placas ou PCs; revisão upstream.

### User stories

- **US-01 — Boot automático:** *Como usuário, quero ligar o PC e ter o unlock aplicado sem pressionar teclas.* Aceite: stick em `Boot Option #1`; `FINAL status=0 attempted=1 clean=1`. Evidência: 1 boot validado (PASS); repetição pendente.
- **US-02 — Falha segura:** *Se o stick estiver inválido, quero cair no Windows sem liberar o driver.* Aceite: preflight falha → aviso + Windows; `driver_release=0`, `attempted=0`. Status: implementado; teste em hardware pendente.
- **US-03 — Integridade do stick:** *Não quero que o unlock ou o Windows corrompam os assets.* Aceite: wrapper sem `HLS`; filho sem escrita antes dos assets; volume desmontado; `chkdsk` limpo. Evidência: staging + boot de sucesso com arquivos intactos.
- **US-04 — Diagnóstico auditável:** *Quero um `REPORT.TXT` completo.* Aceite: hashes dos assets, transação e estado final legíveis. Evidência: PASS (14.577 B, SHA-256 `2a36dfb7…`).
- **US-05 — Ganho de throughput:** *Quero medir o ganho real de Tensor Cores.* Aceite: uplift consistente stock × desbloqueado no mesmo benchmark. Status: desbloqueado 61,80 TFLOPS FP16 (1 execução); baseline stock pendente.

### Métricas de aceite

| Métrica | Meta | Estado |
| :--- | :--- | :--- |
| Testes de host | 22/22 PASS | ✅ `AllPassed=true` (mock/replay; não cobre `GU_LOCAL_*`) |
| Preflight dos assets | 5/5 hashes válidos | ✅ `CHECK stage=assets status=0` |
| Transação | `result=0`, `fault=0`, `FLR=1` | ✅ `REPORT.TXT` do boot 21:23:44 |
| Estado final | `status=0`, `attempted=1`, `clean=1` | ✅ `FINAL status=0 stage=transaction attempted=1 driver_release=0 clean=1` |
| Windows pós-unlock | Driver OK + `nvidia-smi` | ✅ Driver 621.47; `nvidia-smi` ok |
| Throughput | Uplift stock × desbloqueado | 🟡 Desbloqueado 61,80 TFLOPS FP16 (1 run, GPU compartilhada); stock pendente |
| Repetibilidade | 10 boots frios consecutivos | 🔴 1 boot validado |
| Fallback em hardware | Asset corrompido → Windows sem release | 🔴 Não testado em hardware |

---

[![Join our Discord community](https://img.shields.io/badge/Join%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/WjKsjEqxF)
[![View compatibility and supported configurations](https://img.shields.io/badge/Compatibility-455A64?style=for-the-badge)](docs/COMPATIBILITY.en.md)
[![Contribute research and improvements](https://img.shields.io/badge/Contribute-37474F?style=for-the-badge&logo=github&logoColor=white)](docs/CONTRIBUTING.en.md)

## Start here

**Want to find out about your PC or help report compatibility? Start with a Windows-only check.** You do not need to attempt an unlock.

| Your goal | What to do |
| :--- | :--- |
| **I'm new. What information should I report?** | [Beginner guide: check your PC and share results](docs/START-HERE.en.md) |
| **I want an all-in-one GUI / launcher** | [Launch Utility & Management Tool](#all-in-one-gui--cli-management-utility) (`tools/Launch-Utility.cmd`) |
| **I already have capture files from my PC** | [Check those files offline](docs/START-HERE.en.md#2--check-existing-files) |
| **I want to know which setups have worked** | [Reported setups and their limits](docs/CONFIRMED-SETUPS.en.md) |
| **I'm ready to investigate an unlock** | [Check the exact configuration and boot route first](docs/COMPATIBILITY.en.md) |

### Quick check · No reboot

Download **Code → Download ZIP**, extract it, and open PowerShell in the extracted project folder. With Python 3.10+ installed, run:

```powershell
python -I .\tools\collect_compatibility.py
```

This prints hardware/driver information; it does not unlock, change settings or upload anything. **`not-assessed` and `can_unlock: false` are normal.** Remove personal details from the output, then paste the reviewed text into a [compatibility report](https://github.com/impacifist/Windows-GPU-UNLOCK/issues/new?template=compatibility.yml). Do not attach firmware or raw dumps.

> [!TIP]
> No Python or terminal experience? The [step-by-step guide](docs/START-HERE.en.md) explains how to start, what the result means and what to share. You can also enter hardware details manually; no EFI test is required to report findings.

### All-in-One GUI & CLI Management Utility

For an integrated, end-to-end management experience within Windows, use the **Windows GPU UNLOCK Management Utility**:

- **One-Click Batch Launcher**:
  ```bat
  .\tools\launch-utility.cmd
  ```
  *(Double-click in Explorer or invoke from cmd.exe/PowerShell. Automatically prompts for Administrator elevation when needed, or launches in read-only user mode for diagnostics.)*

- **PowerShell Launcher**:
  ```powershell
  # Launch the dark-themed WPF desktop GUI
  .\tools\launch-utility.ps1

  # Or run in headless command-line mode (e.g. audit hardware)
  .\tools\launch-utility.ps1 -Cli -Action Audit
  ```

**Included Capabilities:**
- **System & GPU Audit**: Inspects motherboard, BIOS version, CPU, and NVIDIA GPU PCI identifier topology.
- **Safety Pre-Flight Verification**: Assesses Secure Boot status, Fast Startup (`HiberbootEnabled`), BitLocker encryption state, and bootloader integrity.
- **1-Click Firmware Assets Acquisition**: Automatically downloads and verifies required proprietary NVIDIA GA102 firmware blobs (`assets/*.bin`) against `unlock\assets.json`.
- **USB Unlock Deployer**: Auto-detects connected FAT32 USB drives and stages `BOOTX64.EFI` and payload assets.
- **Offline Compatibility Checker**: Evaluates pre-boot EFI capture artifacts (`DIAGnn.TXT`, `IMGnn.BIN`, `PROM.BIN`) and supports side-by-side JSON report comparison.
- **Verification & Telemetry**: Queries live `nvidia-smi` sensors and provides guidance for cuBLAS tensor benchmark verification.
- **1-Click Emergency Recovery**: Restores the stock Windows Boot Manager (`{bootmgr}`) at priority #1 in UEFI NVRAM via `bcdedit`.

For complete parameter references, tab breakdowns, and automation options, refer to the [Management Utility Guide](tools/gpu_unlock_utility/README.md).

## Community

Join our [Discord community](https://discord.gg/WjKsjEqxF) for conversations,
work-in-progress findings, and collaborative development and research.
Keep substantial research results, reproducible test reports, code reviews,
and project decisions in [GitHub issues](https://github.com/impacifist/Windows-GPU-UNLOCK/issues)
and pull requests so everyone can find and review them. Please read the
[community rules](docs/DISCORD-RULES.en.md).

## GPU support

**Success reports apply to specific cards and systems, not every card of the same
GPU model.** Check the linked motherboard, BIOS and card requirements before building.

| GPU | Current status | Details |
|---|---|---|
| **RTX 3060 12GB (GA104 / GA106)** | Hardware success reported; headless USB only | [GA104](docs/COMPATIBILITY.en.md#profile-4-asus-prime-b660-plus-d4--rtx-3060-12gb-headless-usb) · [GA106](docs/COMPATIBILITY.en.md#profile-5-gigabyte-h610m-h--rtx-3060-12gb-ga106-headless-usb) |
| **RTX 3060 Ti 8GB (24c9 / GA104)** | Contributor LOCAL USB success reported; experimental automatic profile | [Exact conditions](docs/COMPATIBILITY.en.md#reported-local-profile-success) |
| **RTX 3070 8GB (2484 / GA104)** | Contributor LOCAL USB success reported; experimental automatic profile | [Exact conditions](docs/COMPATIBILITY.en.md#reported-local-profile-success) |
| **RTX 3070 Ti 8GB** | Hardware success reported; internal headless | [Supported configuration](docs/COMPATIBILITY.en.md#profile-2-asus-tuf-b660m-e-d4--rtx-3070-ti-aggregate-console) |
| **RTX 3080 12GB (220a / GA102)** | Contributor USB success; narrow experimental LOCAL admission, with reported DP recovery limitation | [Exact setup and evidence](evidence/b550-3080-12gb-local/README.md) |
| **RTX 3080 10GB LHR (2216 / GA102)** | Hardware success reported; internal headless; exact Maxsun B760M D4 profile (five attended runs) | [Profile 7](docs/COMPATIBILITY.en.md#profile-7-maxsun-ms-terminator-b760m-d4--rtx-3080-lhr-aggregate-console) |
| **Other RTX 3080 / RTX 3080 Ti** | Private/research success reports; not general upstream profile support | [Setup audit](docs/CONFIRMED-SETUPS.en.md) |
| **RTX 3090 FE 24GB** | Hardware success recorded; internal headless; original B650M AMD-retained multi-display experiment | [Supported configuration](docs/COMPATIBILITY.en.md#profile-1-asus-tuf-b650m--rtx-3090-fe-original) |
| **RTX 3090 Ti 24GB** | Hardware success reported; route depends on exact system | [X870 USB](docs/COMPATIBILITY.en.md#profile-3-gigabyte-x870-aorus-elite-wifi7--rtx-3090-ti-headless-usb) · [B660M internal](docs/COMPATIBILITY.en.md#profile-6-asus-tuf-b660m-e-d4--colorful-rtx-3090-ti-internal) |

The [compatibility guide](docs/COMPATIBILITY.en.md) lists exact build profiles and
distinguishes maintainer tests from contributor reports. Results concern their
recorded builds; later main-branch hardening has host/build checks, **not a new
physical boot or recovery test**.

The latest tagged release, **v0.3.1, is a source-only pre-release**. This source
tree has changes beyond that tag, including the USB route and X870 profile; those
are not a newly published release. Build locally with your own partition GUIDs.
Firmware assets and private, partition-specific EFI binaries are not bundled.

[All reported working setups and profile coverage](docs/CONFIRMED-SETUPS.en.md) · [Complete issue audit](docs/ISSUE-AUDIT.en.md).

## Choose the correct boot path

| Path | Display and input | Instructions |
|---|---|---|
| **Internal headless** | B650M/3090 FE or B660M/3070 Ti / 3090 Ti profile; monitors on RTX; display temporarily removed; no T/U/Enter | [Internal headless guide](docs/HEADLESS.en.md) |
| **Headless USB** | Reported RTX 3060 / 3090 Ti configurations; profile-specific wrapper and child on a FAT32 USB stick | [Headless USB guide](docs/HEADLESS-USB.en.md) |
| Internal AMD-display manual / Auto | Original B650M profile, motherboard/iGPU display preserved; manual variant requires U | [Existing internal guide](docs/INTERNAL-BOOT.en.md) |
| Legacy USB manual | Original AMD/iGPU display profile; U once, then Boot Override to Windows without reset | [Legacy USB guide](docs/GUIDE.en.md) |

For the original B650M machine with one motherboard display and two RTX displays,
see the opt-in [AMD-retained experiment](research/amd-retained/README.md).
One manual boot succeeded on its recorded private build; automatic boot and the
integrated revision still require their own physical verification.

X870, B660-PLUS and H610M are not wired into `Configure.ps1` or `Headless.ps1`; use the USB guide.
USB packages can also be built for the first two profiles, but their recorded
internal boots do not validate those USB routes. The legacy USB EFI retains its
AMD display requirement. BIOS priority `USB → Windows` alone does not implement
direct handoff.

## Internal headless quick start

<details>
<summary><strong>Advanced · Exact-profile internal headless setup</strong></summary>


**This example is for the default B650M / RTX 3090 FE profile.** For B660M,
select `-HardwareProfile b660m-3070ti` in both configuration and build as described
in [compatibility](docs/COMPATIBILITY.en.md). X870 uses the separate USB route.

Read the [full guide and recovery procedure](docs/HEADLESS.en.md) before changing
boot settings. Use the exact supported hardware, Secure Boot disabled, a fully
decrypted Windows C: with BitLocker protection off, and a connected keyboard.
The tools do not disable encryption.

Preserve the **existing Windows ESP and recovery partition**. Prepare a separate
GPT FAT32 **EFI System Partition of at least 1 GiB**, with a letter such as U:.
Tools do not create, shrink, delete or format partitions. An ordinary FAT32 data
partition alone is not the required ESP.

You need Python 3.9+, clang/lld-link **20.1.8**, the pinned repository dependencies
and five locally obtained [firmware assets](docs/ASSETS.en.md).
Host integration tests additionally need MSVC/Windows SDK and private fixtures.

From an administrator PowerShell in the repository root:

```powershell
# Replace the GUID and tool paths with your own values.
.\internal-boot\Configure.ps1 -UnlockDriveLetter U `
  -WindowsEspGuid 'YOUR-WINDOWS-ESP-GUID'
.\research\headless\build-unlock.ps1 `
  -Clang 'C:\TOOLS\LLVM20\bin\clang.exe' `
  -LldLink 'C:\TOOLS\LLVM20\bin\lld-link.exe'

# Stage and append a separate F8 test entry; retain existing boot priority.
.\internal-boot\Headless.ps1 -Assets '.\assets' -Register
```

Without an action switch, `Headless.ps1 -Assets '.\assets'` only stages files.
Configuration and build do not register a boot entry.

1. Save work and fully power off. On the tested ASUS firmware, select
   **F8 → GPU Headless UNLOCK - EXPERIMENTAL**.
2. **Wait without T, U or Enter.** Initial Esc within five seconds skips release
   and unlock and boots Windows directly.
3. The screen becomes black while the RTX GOP is removed. The child attempts
   once and the wrapper starts Windows directly. Do not reset between unlock and
   Windows. Confirm display recovery and [measure](docs/BENCHMARK.en.md).
4. Only after that F8 test succeeds, enable default automatic boot:

   ```powershell
   .\internal-boot\Headless.ps1 -EnableAutomatic -ConfirmedSuccess
   ```

That explicit action places headless first and Windows Boot Manager second and
disables Windows Fast Startup. Test registration alone does not. Publishing this
release does not change the research PC's current default boot selection.

**The two Esc windows differ:** initial wrapper Esc boots Windows without release;
the later three-second child Esc window is after release and cancels into a stop.
It does not restore the display or continue to Windows. On failure or if Windows
does not return, fully power off and choose **F8 → Windows Boot Manager**.

```powershell
.\internal-boot\Headless.ps1 -RestoreWindowsFirst
```

Windows-first recovery is independent of experimental EFI/build artifacts and
still works without saved state. Restoring the prior Fast Startup setting needs
that state; retain it and backups. [Recovery details](docs/HEADLESS.en.md#recovery).


</details>

## Original B650M results and limits

The original B650M hardware run's successful child reported SS0 `0x88888888`, SS1 `0x8`, BME disabled, zero
remaining mappings, completed cleanup and one FLR. The wrapper verified the released
topology before Windows entry. Windows display recovery was observed by the operator.

| CUDA 12.6 / cuBLAS 12.6, 4096 × 4096 | Three-run median |
|---|---:|
| FP32 pedantic | 22.85 TFLOPS |
| FP16 Tensor / FP32 accumulation | 124.97 TFLOPS |
| BF16 Tensor / FP32 accumulation | 128.93 TFLOPS |

Future runs of the [benchmark tool](docs/BENCHMARK.en.md) also measure TF32 separately.
The historical measurements above predate that addition and have no TF32 result.

There is **no contemporary controlled locked baseline** for this headless boot,
so these values do not establish an unlock percentage. They do not establish game
or ComfyUI gains, long-term stability, sleep/hibernate resume or repeated automatic
cold-boot reliability. [Sanitized measurements](evidence/headless-handoff/summary.json)
and [earlier results](docs/RESULTS.en.md) describe separate experiments.

For the other machines' measurements, see [B660M Profile 2](docs/COMPATIBILITY.en.md),
[X870 USB evidence](evidence/x870-3090ti-usb/README.md) and
[B660-PLUS / 3060 USB evidence](evidence/b660plus-3060-usb/README.md) (controlled locked
baseline: FP16 1.88–1.92×, BF16 1.92–1.95×, TF32 1.93–1.94× over two boots). Those results are tied
to their reported builds; a later successful build or host test does not extend
the physical test record.

## Check existing captures

An [offline compatibility checker](docs/CHECK-COMPATIBILITY.en.md) explains whether
existing probe captures fit the automatic local-profile route and what is missing.
It needs only Python 3.10+ and runs no probe or unlock:

```powershell
python -I research/profile/check-compatibility.py "D:\RTX3090-UNLOCK"
```

A candidate still needs profile generation, host tests and hardware validation.
An out-of-scope result does not rule out an exact existing fixed profile.
Use `--json` for a reviewed-shareable report with limited model/topology observations;
paste it into the optional offline report field in a [compatibility issue](https://github.com/impacifist/Windows-GPU-UNLOCK/issues/new?template=compatibility.yml).
The guide also covers comparing two reports to investigate common differences.

## Implementation and boundaries

The [GPU family layer](docs/GPU-FAMILIES.en.md) shares reviewed GA102/GA104/GA106
traits and identical firmware templates, while exact card/platform pins remain
separate. Existing profile names and support scope are unchanged.

Headless is a separate compile-time profile. Exact GPU/PROM/PCI state, firmware
driver code, ownership, cold state, immutable selectors and cleanup checks remain.
The child logs to files only and rejects physical GOP reappearance or changed
console/input interfaces. Ordinary builds retain their AMD display guards.
Do not remove checks or substitute a PROM hash to force another machine through.

| Path | Purpose |
|---|---|
| `tools/` | Convenience launchers (`Launch-Utility.cmd`/`.ps1`), GUI/CLI management utility, firmware downloader, and compatibility tools |
| `internal-boot/`, `research/headless/` | Internal/headless source, local build, installation and host tests |
| `unlock/`, `release/` | Preserved legacy USB manual implementation and historical artifacts |
| `benchmark/`, `evidence/` | Measurement tools and selected public evidence |
| `docs/` | Compatibility, assets, boot guides and limitations |

No VBIOS flashing or Windows driver replacement is part of the procedure.
Driver 617.14 was unchanged in the documented run. Host mock tests do not add hardware
support. New systems require [compatibility reporting](docs/CONTRIBUTING.en.md) and
[portability validation](docs/PORTABILITY.en.md). A machine inside the hardware-proven envelope
can build and test its own local profile with the [new-machine pipeline](docs/NEW-MACHINE.en.md).
This experimental workflow inventories NVIDIA display devices, but deep capture is
limited to one reviewed RTX 3090 / 3090 Ti, RTX 3060 12GB, RTX 3060 Ti `24c9` or RTX 3070 `2484` identity in the reviewed PCI/BAR state.
The generic probe also records optional parent PCI information when its observation
conditions match, helping investigate motherboard differences. This does not enable an unlock or correct PCI state. A generated local
profile does not add another verified machine profile. USB write builds require all
22 host jobs, including fresh PCI identity checks, input policy and the topology-specific complete driver-release replay, and unchanged profile,
fixtures and build inputs; hardware validation is still required. Within this envelope
the generic probe discovers the bus automatically and the generated profile pins it per
machine. An optional `-TargetBus` constrains discovery and resumed captures.
LOCAL discovery also accepts captured PNP0A03/PNP0A08 root identities and up to 16 PCI
path nodes, pinning the complete ancestry and checking the exact PCI parent. This
experimental bridge-chain support still requires per-machine validation.
LOCAL discovery and generation can pin a unique target on any 16-bit PCI segment.
Prepare, release and PCI access must match that segment as well as the captured bus;
nonzero-segment operation is experimental and still needs physical validation.
Single-RTX systems may have no iGPU or separate EDID driver on the non-aggregate path.
Without a separate EDID driver, non-aggregate LOCAL generation/replay accepts one
to four unique NVIDIA display children. Three/four-child paths remain experimental;
four-child coverage is host-only. EDID-driver and aggregate generation retain a two-child limit.
Recognized AMI aggregate consoles with one or
two display children can generate an experimental local profile and require their own
prepare/release replay; this does not establish another hardware success. Multiple NVIDIA GPUs are not generated.
Staging the unlock package needs `-StageUnlock`.

## License and attribution

The port and reused core are **GPL-2.0-only**; EDK2 and separately attributed
components retain their licenses. Based on
[rough2515-hub/rtx3080-unlock-public](https://github.com/rough2515-hub/rtx3080-unlock-public/tree/a08254d269af30ace9e57237abd3d8e6c261e8f5)
and [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock/tree/0ebdb1c6308b6a2072be5bf04513472942541956).
Preserve [LICENSE](LICENSE), [third-party notices](THIRD_PARTY_NOTICES.md) and
[change history](CHANGES.md). NVIDIA firmware, PROM/BIOS images, drivers and CUDA
DLLs are not redistributed in this source release.
