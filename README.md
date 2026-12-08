&lt;div align=&quot;center&quot;&gt;

&lt;img width=&quot;100%&quot; src=&quot;https://capsule-render.vercel.app/api?type=waving&amp;color=0:030708,50:0b2e23,100:10b981&amp;height=180&amp;section=header&amp;text=AKIF%20MOHAMED%20J&amp;fontSize=46&amp;fontColor=00ff88&amp;fontAlignY=38&amp;desc=VLSI%20Physical%20Design%20%C2%B7%20Crypto%20Silicon%20%C2%B7%20RTL%20%E2%86%92%20GDSII&amp;descAlignY=62&amp;descSize=16&amp;descColor=9ef7d4&amp;animation=fadeIn&quot; alt=&quot;Akif Mohamed J — Silicon Banner&quot;/&gt;

&lt;a href=&quot;https://akifmohamed.github.io/akif-portfolio/&quot;&gt;
  &lt;img src=&quot;https://readme-typing-svg.demolab.com?font=JetBrains+Mono&amp;weight=600&amp;size=20&amp;duration=2800&amp;pause=900&amp;color=00FF88&amp;center=true&amp;vCenter=true&amp;width=880&amp;lines=PhoenixCore+OS0176+%E2%86%92+SCL+0.8+%C2%B5m+MPW+Tapeout+(100%25+LVS+Pass);RTL+%E2%86%92+GDSII+across+SCL+0.8+%C2%B5m+%C2%B7+SAED+32+nm+%C2%B7+SkyWater+130+nm;Crypto+Hardware+%C2%B7+Scan+DFT+%26+MBIST+%C2%B7+Basys3+QSPI+FPGA+Proof;Student+Co-ordinator+%E2%80%94+ELEVIX+1.0+%26+Zentronix+&#39;26+(GCE+Srirangam)&quot; alt=&quot;Typing SVG&quot; /&gt;
&lt;/a&gt;

<br/>

&lt;a href=&quot;https://akifmohamed.github.io/akif-portfolio/&quot;&gt;&lt;img src=&quot;https://img.shields.io/badge/Interactive_Portfolio-00FF88?style=for-the-badge&amp;logo=vercel&amp;logoColor=030708&quot; alt=&quot;Interactive Portfolio&quot;/&gt;&lt;/a&gt;
&lt;a href=&quot;https://www.linkedin.com/in/akifmohamed&quot;&gt;&lt;img src=&quot;https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white&quot; alt=&quot;LinkedIn&quot;/&gt;&lt;/a&gt;
&lt;a href=&quot;mailto:akifmohamed2217@gmail.com&quot;&gt;&lt;img src=&quot;https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&amp;logo=gmail&amp;logoColor=white&quot; alt=&quot;Gmail&quot;/&gt;&lt;/a&gt;
&lt;a href=&quot;https://elevix-1-0.onrender.com/&quot;&gt;&lt;img src=&quot;https://img.shields.io/badge/ELEVIX_1.0_Portal-00F0FF?style=for-the-badge&amp;logo=lightning&amp;logoColor=030708&quot; alt=&quot;ELEVIX 1.0 Portal&quot;/&gt;&lt;/a&gt;

<br/>

&lt;img src=&quot;https://komarev.com/ghpvc/?username=akifmohamed&amp;color=10b981&amp;style=flat-square&quot; alt=&quot;Profile Views&quot;/&gt;
&amp;nbsp;
&lt;img src=&quot;https://img.shields.io/badge/Open_to_Work-Physical_Design_%C2%B7_ASIC/SoC_%C2%B7_DFT_%C2%B7_FPGA-00FF88?style=flat-square&amp;labelColor=0d1117&quot; alt=&quot;Open to Work&quot;/&gt;
&amp;nbsp;
&lt;img src=&quot;https://img.shields.io/badge/SCL_0.8%C2%B5m_Shuttle-OS0176_100%25_LVS-FF6B35?style=flat-square&amp;labelColor=0d1117&quot; alt=&quot;SCL OS0176&quot;/&gt;

&lt;/div&gt;

---

## `01 // SILICON_MANIFEST`

```yaml
engineer:    "Akif Mohamed J"
education:   "B.E. ECE (2023–2027) — Government College of Engineering, Srirangam"
focus:       ["RTL-to-GDSII Physical Design", "Hardware Security & Crypto RTL", "DFT (Scan + MBIST)", "FPGA Validation"]
pdks_proven: ["SCL 0.8 µm (cp8d — OS0176)", "Synopsys SAED 32 nm", "SkyWater Sky130A (130 nm)"]
fpga_lab:    "Digilent Basys3 (Artix-7 · Spansion S25FL128S QSPI Flash)"
leadership:  ["Team Lead — PhoenixCore (NEXUS V)", "Student Co-ordinator — ELEVIX 1.0", "Overall Coordinator — Zentronix '26"]
portfolio:   "https://akifmohamed.github.io/akif-portfolio/"  # Includes 8 live browser hardware simulators
```

---

## `02 // FLAGSHIP_SILICON — PHOENIXCORE (OS0176)`

> **VConnecTech Engineering Marathon 2026 (`Team NEXUS V · M2026-165 · Round-03 #13/28`) & eChipHub–SCL `0.8 µm` MPW Shuttle-I (`OS0176`)**

&lt;table&gt;
&lt;tr&gt;
&lt;td width=&quot;54%&quot; valign=&quot;top&quot;&gt;

### 🔥 [PhoenixCore — Secure Energy-Aware Checkpoint Engine](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fakifmohamed%2FPhoenixCore-M2026-165)

Synthesizable **RV32I + INT8 TinyML MAC** checkpoint SoC engineered for batteryless energy-harvesting edge nodes:

- **PC-WMC:** Pre-crypto zero-word mask compression cuts SPI FRAM save energy by **41.3%–49.9%** (`7.70 µJ` vs DiCA'23 `15.38 µJ`)
- **SH-PDAT:** Closed-loop `ΔV` trigger survives **45% capacitor aging** (`100 → 55 µF`, holding `V_end ≥ 1.838 V`)
- **CLJ-HPR:** Atomic `0x5043` commit + 2-block hot-priority restore delivers **`89.6 µs` wake-up** (**`8.8×–33.5×` faster**)
- **1-Cycle Zeroizer:** Monotonic anti-rollback MAC wipes the 128-bit AES key in **1 clock cycle** on tamper (`1,000/1,000` fault trials passed)
- **Multi-PDK Signoff:** **SCL `0.8 µm` `OS0176`** (`4×4 mm` DIP40, **100% LVS pass**, `0.00 ns` STA @ `5 MHz`) + **Sky130A** (`78/78` clean) + **Basys3 QSPI FPGA**

[GitHub Repo](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fakifmohamed%2FPhoenixCore-M2026-165)
[Live Demo](https://www.google.com/search?q=https%3A%2F%2Fyoutu.be%2FzddmPC3iUGQ)
[Interactive Sim](https://www.google.com/search?q=https%3A%2F%2Fakifmohamed.github.io%2Fakif-portfolio%2F%23phoenixCard)

&lt;/td&gt;
&lt;td width=&quot;46%&quot; align=&quot;center&quot; valign=&quot;middle&quot;&gt;
  &lt;a href=&quot;https://github.com/akifmohamed/PhoenixCore-M2026-165&quot;&gt;
    &lt;img src=&quot;https://raw.githubusercontent.com/akifmohamed/PhoenixCore-M2026-165/main/docs/proofs/scl08_os0176/01_scl08_os0176_full_chip_4x4mm.png&quot; width=&quot;100%&quot; alt=&quot;PhoenixCore SCL 0.8 um OS0176 4x4mm Full Chip Layout&quot;/&gt;
  &lt;/a&gt;
  <br/>

  &lt;sub&gt;&lt;b&gt;SCL 0.8 µm (cp8d) · Silicon ID &lt;code&gt;OS0176&lt;/code&gt;&lt;/b&gt; — 4×4 mm 40-pin DIP CoB · 100% LVS Pass&lt;/sub&gt;
&lt;/td&gt;
&lt;/tr&gt;
&lt;/table&gt;

---

## `03 // SILICON & HARDWARE MATRIX`

| Project | Domain / PDK | Key Signoff & Verification Proof | Live Sim |
| :--- | :--- | :--- | :---: |
| 🔥 [PhoenixCore-M2026-165](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fakifmohamed%2FPhoenixCore-M2026-165) | RV32I Checkpoint SoC · `SCL 0.8 µm` + `Sky130A` | `OS0176` 100% LVS · `-49.9%` energy · `89.6 µs` wake · `1,000/1,000` sim · Basys3 QSPI | [⚡ Sim](https://www.google.com/search?q=https%3A%2F%2Fakifmohamed.github.io%2Fakif-portfolio%2F%23phoenixCard) |
| 💧 [chipcraft3.0-logic\_duo](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fakifmohamed%2Fchipcraft3.0-logic_duo) | Smart Water Scheduler · `Synopsys SAED32` | One-hot skip-to-fit arbiter · `13/13` VCS · DC `+5.71 ns` · ICC2 `+3.07 ns` · `0 DRC` | [⚡ Sim](https://www.google.com/search?q=https%3A%2F%2Fakifmohamed.github.io%2Fakif-portfolio%2F%23logicduoCard) |
| 🛡️ [VELTRAXX26-PS16-QuadraX](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fakifmohamed%2FVELTRAXX26-PS16-QuadraX) | Bidirectional AES-128 SoC · `AXI4-Lite` | Shared `GF(2⁸)` S-Box/InvS-Box · 1-cycle `1,408`-bit wipe · `9/9` NIST · Basys3 | [⚡ Sim](https://www.google.com/search?q=https%3A%2F%2Fakifmohamed.github.io%2Fakif-portfolio%2F%23veltraxxCard) |
| 🔐 [AES-Crypto-SoC](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fakifmohamed%2FAES-Crypto-SoC) | AES-128 Accelerator · `Sky130A` · IEEE VLSIA'26 | `745/745` Scan DFT · `March C⁻` MBIST · 9-corner `+7.22 ns` · `200 ns` Basys3 | [⚡ Sim](https://www.google.com/search?q=https%3A%2F%2Fakifmohamed.github.io%2Fakif-portfolio%2F%23aesCard) |
| 🧮 [PipeCore-GDS](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fakifmohamed%2FPipeCore-GDS) | 8-Bit 2-Stage Pipelined ALU · `Sky130A` | `100 MHz` · `+1.91 ns` setup · `+0.28 ns` hold · `0 DRC / LVS` clean | [⚡ Sim](https://www.google.com/search?q=https%3A%2F%2Fakifmohamed.github.io%2Fakif-portfolio%2F%23pipecoreCard) |
| 🧠 **APEX NeuralEdge** | 6-Layer Edge-AI PCB · `Altium Designer 2025` | `STM32H7` + `Coral TPU` + `iCE40 FPGA` · `50/90/100 Ω` impedance stackup | [⚡ Sim](https://www.google.com/search?q=https%3A%2F%2Fakifmohamed.github.io%2Fakif-portfolio%2F%23apexCard) |

---

## `04 // EDA & HARDWARE TOOLCHAIN`

&lt;div align=&quot;center&quot;&gt;

**Physical Design & Signoff**
<br/>
&lt;img src=&quot;https://img.shields.io/badge/Synopsys_DC_&amp;_ICC2-5A2D82?style=flat-square&amp;logoColor=white&quot; alt=&quot;Synopsys DC and ICC2&quot;/&gt;
&lt;img src=&quot;https://img.shields.io/badge/OpenLane_2-10B981?style=flat-square&amp;logoColor=white&quot; alt=&quot;OpenLane 2&quot;/&gt;
&lt;img src=&quot;https://img.shields.io/badge/SCL_0.8%C2%B5m_(cp8d)-FF6B35?style=flat-square&amp;logoColor=white&quot; alt=&quot;SCL 0.8um&quot;/&gt;
&lt;img src=&quot;https://img.shields.io/badge/SAED_32nm-3EC7FF?style=flat-square&amp;logoColor=030708&quot; alt=&quot;SAED 32nm&quot;/&gt;
&lt;img src=&quot;https://img.shields.io/badge/SkyWater_Sky130A-00C7B7?style=flat-square&amp;logoColor=030708&quot; alt=&quot;Sky130A&quot;/&gt;
&lt;img src=&quot;https://img.shields.io/badge/OpenROAD_&amp;_OpenSTA-1F2937?style=flat-square&amp;logoColor=00FF88&quot; alt=&quot;OpenROAD&quot;/&gt;
&lt;img src=&quot;https://img.shields.io/badge/KLayout_&amp;_Magic_DRC-1F2937?style=flat-square&amp;logoColor=00F0FF&quot; alt=&quot;KLayout&quot;/&gt;
&lt;img src=&quot;https://img.shields.io/badge/Netgen_LVS-1F2937?style=flat-square&amp;logoColor=FF9F1C&quot; alt=&quot;Netgen LVS&quot;/&gt;

<br/><br/>

**RTL, Verification, FPGA & PCB**
<br/>
&lt;img src=&quot;https://img.shields.io/badge/Verilog_HDL-00599C?style=flat-square&amp;logoColor=white&quot; alt=&quot;Verilog&quot;/&gt;
&lt;img src=&quot;https://img.shields.io/badge/Synopsys_VCS-5A2D82?style=flat-square&amp;logoColor=white&quot; alt=&quot;Synopsys VCS&quot;/&gt;
&lt;img src=&quot;https://img.shields.io/badge/Icarus_&amp;_GTKWave-1F2937?style=flat-square&amp;logoColor=00FF88&quot; alt=&quot;Icarus Verilog&quot;/&gt;
&lt;img src=&quot;https://img.shields.io/badge/Xilinx_Vivado_&amp;_Basys3-E01F27?style=flat-square&amp;logoColor=white&quot; alt=&quot;Xilinx Vivado&quot;/&gt;
&lt;img src=&quot;https://img.shields.io/badge/Cadence_Virtuoso_&amp;_HSPICE-B91C1C?style=flat-square&amp;logoColor=white&quot; alt=&quot;Cadence Virtuoso&quot;/&gt;
&lt;img src=&quot;https://img.shields.io/badge/Altium_Designer_2025-A5915F?style=flat-square&amp;logoColor=030708&quot; alt=&quot;Altium Designer&quot;/&gt;
&lt;img src=&quot;https://img.shields.io/badge/Python_&amp;_Bash_&amp;_Tcl-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white&quot; alt=&quot;Python Bash Tcl&quot;/&gt;

&lt;/div&gt;

---

## `05 // LEADERSHIP & EXPERIENCE`

- ⚡ **Student Co-ordinator — [ELEVIX 1.0](https://www.google.com/search?q=https%3A%2F%2Felevix-1-0.onrender.com%2F)** *(Dept. of ECE, GCE Srirangam · Oct 2026)* — Directed a 12-hour intra-college hackathon spanning **5 domains** (Embedded, IoT, AI/ML/DL, VLSI, Fullstack) and **60 problem statements** with Anti-AI Core auditing and live Round-2 Surprise Twist release.
- 🏛️ **Overall Coordinator — Zentronix '26** *(GCE Srirangam)* — Led end-to-end operations and technical tracks for a national-level symposium (`150+` participants).
- 🔧 **Embedded Systems with AI & IoT Intern — NSIC Technical Services Centre, Chennai** *(Govt. of India Enterprise · Cert `#57300`)* — On-site microcontroller firmware, edge AI deployment, and IoT telemetry pipelines.
- 🧪 **VLSI Domain Intern — InternPe** *(Remote)* — Analog IC schematics, DC/AC/transient sweeps, and DRC/LVS verification in Cadence Virtuoso & HSPICE.

---

## `06 // LIVE GITHUB TELEMETRY`

&lt;div align=&quot;center&quot;&gt;

&lt;img height=&quot;168&quot; src=&quot;https://github-readme-stats-three-sage.vercel.app/api?username=akifmohamed&amp;show_icons=true&amp;count_private=true&amp;hide_border=true&amp;bg_color=0d1117&amp;title_color=00ff88&amp;icon_color=00f0ff&amp;text_color=c9d1d9&amp;border_radius=10&quot; alt=&quot;Akif GitHub Stats&quot;/&gt;
&amp;nbsp;
&lt;img height=&quot;168&quot; src=&quot;https://github-readme-stats-three-sage.vercel.app/api/top-langs/?username=akifmohamed&amp;layout=compact&amp;hide_border=true&amp;bg_color=0d1117&amp;title_color=00ff88&amp;text_color=c9d1d9&amp;border_radius=10&quot; alt=&quot;Top Languages&quot;/&gt;

<br/><br/>

&lt;picture&gt;
  &lt;source media=&quot;(prefers-color-scheme: dark)&quot; srcset=&quot;https://raw.githubusercontent.com/akifmohamed/akifmohamed/main/dist/github-contribution-grid-snake-dark.svg&quot; /&gt;
  &lt;source media=&quot;(prefers-color-scheme: light)&quot; srcset=&quot;https://raw.githubusercontent.com/akifmohamed/akifmohamed/main/dist/github-contribution-grid-snake.svg&quot; /&gt;
  &lt;img alt=&quot;GitHub Contribution Snake&quot; src=&quot;https://raw.githubusercontent.com/akifmohamed/akifmohamed/main/dist/github-contribution-grid-snake-dark.svg&quot; width=&quot;100%&quot;/&gt;
&lt;/picture&gt;

&lt;/div&gt;

---

&lt;div align=&quot;center&quot;&gt;

### 🤝 Open to Internships & Full-Time Hardware Roles
**Physical Design · ASIC / SoC · DFT · FPGA Validation · Hardware Security**

&lt;a href=&quot;https://akifmohamed.github.io/akif-portfolio/&quot;&gt;&lt;img src=&quot;https://img.shields.io/badge/Launch_Interactive_Portfolio-00FF88?style=for-the-badge&amp;logo=vercel&amp;logoColor=030708&quot; alt=&quot;Portfolio&quot;/&gt;&lt;/a&gt;
&lt;a href=&quot;https://www.linkedin.com/in/akifmohamed&quot;&gt;&lt;img src=&quot;https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white&quot; alt=&quot;LinkedIn&quot;/&gt;&lt;/a&gt;
&lt;a href=&quot;mailto:akifmohamed2217@gmail.com&quot;&gt;&lt;img src=&quot;https://img.shields.io/badge/Email_Akif-EA4335?style=for-the-badge&amp;logo=gmail&amp;logoColor=white&quot; alt=&quot;Email&quot;/&gt;&lt;/a&gt;

&lt;img width=&quot;100%&quot; src=&quot;https://capsule-render.vercel.app/api?type=waving&amp;color=0:10b981,50:0b2e23,100:030708&amp;height=95&amp;section=footer&quot; alt=&quot;Footer Wave&quot;/&gt;

&lt;/div&gt;
