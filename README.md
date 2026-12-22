# Basic_SoC_Implementation
SoC 기본 블럭, Peripheral Macro 설계 및 RTL-to-GDSII

## 🫡 어서오세요
환영합니다!! SoC 102에서는 ASIC의 RTL-to-GDSII Flow를 따라 Logic을 Physical Implementation해보아요!!

기본 논리회로부터 FSM까지 Verilog로 설계하고, 시뮬레이션 → 합성 → 배치배선(PnR)까지 진행한 스크립트와 결과를 단계별로 모아둔 저장소예요.

## 🍕 구성은 다음과 같아요

1. Background
- 칩을 개발하게 된 사회경제적인 배경과 설계기업의 발달을 함께 살펴보아요.
- 반도체 개발 환경인 Linux와 친해져 보고 CLI(Command Line Interface)의 편리함에 익숙해져 보아요.
- 포트폴리오 구성을 위한 VCS(Version Control System)의 운용방법을 숙지하고 GitHub에 나만의 포트폴리오를 구성해보아요.

2. SoC Component Modeling
- SoC라는 집을 짓기 위한 기본적인 회로 블럭들을 빠르게 점검해요. 조합회로는 물론이거니와 순차회로 그리고 Finite State Machine(FSM)을 가지고 놀다 보면 어느새 SoC 구현을 위한 기본기가 단단해지는 것을 느낄 수 있어요.

3. SoC RTL-to-GDSII
- 쉬운 Digital회로에서 Finite State Machine(FSM)이 포함된 Peripheral을 설계/검증하고 Physical Implementation 해보아요. 여러분은 CODE를 통한 Software 발달의 놀라운 힘을 경험할 수 있을 거예요.

## 📁 폴더 구조

폴더 번호가 곧 설계 Flow 순서예요.

| 폴더 | 단계 | 내용 |
| --- | --- | --- |
| [`0_DOCS`](0_DOCS) | 문서 | Tiny Project 중간점검 발표자료 (`.show`) |
| [`1_RTL`](1_RTL) | RTL 설계 | Verilog 소스. `2_TINY_PROJECT`, `4_COMB_LOGIC`, `5_SEQ_LOGIC`, `6_FSM`은 테스트벤치와 Makefile도 함께 있어요 |
| [`2_SIM`](2_SIM) | 시뮬레이션 | `1_TASK` 순차회로의 테스트벤치와 Xcelium 실행 결과, 파이프라인 예제(`4_SAMPLE`) |
| [`3_SYN`](3_SYN) | 논리 합성 | 라이브러리(`1_LIB`), 제약조건(`2_CONSTRAINTS`), 블럭별 Genus 스크립트·Netlist·리포트(`5_SYN`) |
| [`4_EC`](4_EC) | 등가성 검증 | 아직 비어 있어요 |
| [`5_APR`](5_APR) | 배치배선 | LIB/LEF/Cap Table/QRC, 입력 Netlist(`6_GLN`), 블럭별 Innovus 작업 결과(`7_APR`) |

각 단계 안에서는 같은 이름의 하위 폴더가 같은 설계를 가리켜요. 예를 들어 `2_TINY_PROJECT`는 `1_RTL`, `3_SYN/5_SYN`, `5_APR/6_GLN`, `5_APR/7_APR`에 모두 있어요.

실습 가이드(PDF)는 [`3_SYN/0_DOCS/LAB_Instruction.pdf`](3_SYN/0_DOCS/LAB_Instruction.pdf)에서 볼 수 있어요.

## 🧩 설계한 블럭

### 기초 논리회로 — `1_RTL/1_TASK/1_LOGIC_CIRCUIT`

같은 회로를 여러 방식으로 모델링해 비교했어요. 파일 이름 끝의 숫자는 대체로 `1` = Gate-level, `2` = Dataflow(`assign`), `3` = Behavioral(`always`)이에요.

- **조합회로 23종** (`1_Comb_logic`): Half/Full Adder, 4-bit Adder, Carry Lookahead, Adder-Subtractor, BCD Adder, Multiplier, Comparator, Decoder, Priority Encoder, MUX, Three-state MUX 등
- **순차회로 14종** (`2_Seq_logic`): SR/D Latch, Master-slave DFF, Posedge DFF, JK/T Flip-flop, 비동기 리셋 DFF, DFF/JKFF/TFF 기반 순차회로, Sequence Detector FSM

### SoC 구성 블럭 — `1_RTL/4_COMB_LOGIC`, `5_SEQ_LOGIC`, `6_FSM`

| 분류 | 블럭 | 설명 |
| --- | --- | --- |
| 조합 | `gpio_mux` | GPIO 핀에 연결할 신호를 고르는 4:1 MUX |
| 조합 | `encoder` | 8개 인터럽트 입력용 Priority Encoder |
| 조합 | `bcd_to_7seg` | BCD → 7-Segment Decoder |
| 조합 | `comparator` | 32-bit 비교기 |
| 조합 | `data_bus_driver`, `multiplexed_bus_driver`, `bidirectional_bus_driver` | 8-bit Three-state 버스 드라이버 3종 |
| 순차 | `d_latch`, `register` | D Latch, 비동기 리셋 레지스터 |
| 순차 | `fdivider` | 파라미터형 클럭 분주기 (기본 10분주) |
| 순차 | `shift_register_sipo` | 8-bit 직렬 입력/병렬 출력 시프트 레지스터 |
| 순차 | `simple_register` | Write Enable이 있는 32-bit 레지스터 |
| FSM | `FSM1`, `FSM2`, `FSM3` | 출력 방식(`assign` / `always` / Registered)을 달리한 Moore Machine |
| FSM | `FSM` | 같은 비트가 3번 이상 연속되면 1을 출력하는 Mealy Machine |

## 🚀 Tiny Project: 3-bit Modulo-6 Down Counter

`counter6_down`은 `i_en`이 1일 때 5 → 4 → 3 → 2 → 1 → 0 → 5로 도는 카운터예요. RTL부터 배치배선까지 진행했고, Antenna·Timing·SI를 고려한 라우팅과 Filler 삽입 후 DRC/Connectivity를 확인했어요.

| 단계 | 결과 |
| --- | --- |
| 시뮬레이션 (Xcelium) | 카운트 순환과 Enable 정지 동작을 로그로 확인 |
| 합성 (Genus) | Cell 15개 (Sequential 3, Combinational 12), 면적 35.226, 전력 약 1.06 µW |
| 합성 타이밍 | Setup Slack +9.218 ns (Clock 주기 10 ns, slow 0.9 V / 125 °C) |
| CTS 후 타이밍 (Innovus) | Setup WNS +9.152 ns, 위반 0개, Density 69.6 % |
| Connectivity | 문제 없음 |
| DRC | **위반 4개** — 전원 링 VDD/VSS 간격 (Metal10, Metal11) |

## 📊 진행 현황

✅ 결과 있음 · 🔺 일부 또는 미해결 · ⬜ 결과 없음

| 설계 | 시뮬레이션 | 합성 | 배치배선 |
| --- | :---: | :---: | :---: |
| 샘플 `counter` | ⬜ | 🔺 재실행한 결과 파일 일부가 비어 있음 | ✅ DRC 위반 0개 |
| Tiny Project `counter6_down` | ✅ | ✅ | 🔺 DRC 위반 4개 |
| `1_TASK` 조합회로 23종 | ⬜ RTL만 있음 | ⬜ | ⬜ |
| `1_TASK` 순차회로 14종 | 🔺 12종 | ✅ 14종 | 🔺 2종 시도, 배치 전 단계 |
| `4_COMB_LOGIC` 7종 | 🔺 `bcd_to_7seg` | ✅ 7종 | 🔺 `gpio_mux` 시도, 배치 전 단계 |
| `5_SEQ_LOGIC` 5종 | 🔺 3종 | ✅ 5종 | ⬜ |
| `6_FSM` Moore 3종 | ✅ 실행 완료 | 🔺 `FSM1`·`FSM2` 실패, `FSM3` 미실행 | ⬜ |
| `6_FSM` Mealy | ⬜ | ✅ | ⬜ |

시뮬레이션은 저장소에 실행 로그가 남아 있는 것만 셌어요. 등가성 검증(`4_EC`)과 GDSII 출력은 아직 없어요.

### 남은 과제
- [ ] Tiny Project 전원 링 간격을 조정해 DRC 위반 4개 해결
- [ ] Moore FSM 수정: 다음 상태 로직이 클럭 `always` 블럭 안에 있어 `FSM1`·`FSM2`가 합성되지 않고(`CDFG-364`), `FSM3`에는 `state` 갱신이 없어요
- [ ] 클럭 포트 이름이 `clk`가 아닌 설계(`1_TASK` 순차회로, `fdivider`)에 맞는 SDC 작성: 지금은 타이밍 경로가 분석되지 않아요
- [ ] Conformal LEC로 RTL ↔ Netlist 등가성 검증
- [ ] GDSII 출력

## ▶️ 실행 방법

Cadence 툴과 라이선스가 설치된 Linux 환경이 필요해요.

### 0. 경로 바꾸기

`my_syn.tcl`과 `sample.view`에는 작업 서버의 절대 경로가 들어 있어요. 저장소 최상위 폴더에서 한 번 실행해 내 경로로 바꿔주세요.

```bash
grep -rl '/home/hah013/' --include='my_syn.tcl' --include='sample.view' . | xargs sed -i -E "s#/home/hah013/Basic_SoC_Implemene?tation#$PWD#g"
```

### 1. 시뮬레이션 (Xcelium)

```bash
cd 1_RTL/2_TINY_PROJECT
make all
```

`make all`은 기존 결과를 지우고(`clean`) 준비 → 컴파일 → Elaboration → 시뮬레이션을 차례로 실행해요. 대부분 SimVision GUI가 열려요.

### 2. 합성 (Genus)

```bash
cd 3_SYN/5_SYN/5_SEQ_LOGIC/4_SHIFT_REGISTER
mkdir -p outputs reports
genus -files my_syn.tcl
```

Netlist와 SDC는 `outputs/`에, 타이밍·전력·면적·QoR 리포트는 `reports/`에 저장돼요.

### 3. 배치배선 (Innovus)

```bash
cd 5_APR/7_APR/2_TINY_PROJECT
innovus -stylus
```

자동 실행 스크립트는 없고 GUI와 명령어로 진행했어요. `innovus.cmd`에 남은 명령 기록과 실습 가이드를 참고해, 아래 순서로 따라가면 돼요.

`read_mmmc` → LEF/Netlist 읽기 → Floorplan → Power Ring/Stripe → `place_design` → `ccopt_design` → `route_design` → `add_fillers` → `check_drc` / `check_connectivity`

### ⚠️ 실행 전에 확인하세요
- `3_SYN/5_SYN/2_TINY_PROJECT/my_syn.tcl`은 `comparator`용 내용이 들어 있어요. 다시 합성하려면 RTL 경로, 파일 이름, 출력 이름을 `counter6_down`에 맞게 바꿔야 해요.
- `1_RTL/4_COMB_LOGIC/4_COMPARATOR/Makefile`의 Top은 `tb_bcd_to_7seg`로 되어 있어요. `tb_comparator`로 바꿔야 해요.
- `1_RTL/0_SAMPLE_SCRIPT/Makefile`과 `2_SIM/4_SAMPLE/Makefile`의 `msim`은 `xmsim`의 오타예요.

## 🔐 실무 개발환경을 고려하여 구성했어요.

- 실습은 반도체 현업 개발 환경 중 하나인 Cadence사의 DDI(Digital Design Implementation), SSV(Silicon Signoff & Verification)를 이용해서 진행해요. 현업과 유사한 환경에서 실습을 경험해 보는 것은 여러분의 취업과 진로에 큰 도움이 될 거예요.

### 🛠️ 도구 모음 및 개발/참조 환경은 다음과 같아요
---------------------
- Cadence Xcelium (22.03) : (美) 케이던스사의 상업용 Logic Simulator
- Cadence Genus (22.17) : RTL을 Gate-level Netlist로 바꿔주는 논리 합성 툴
- Cadence Innovus (22.17) : Floorplan부터 Routing까지 담당하는 배치배선 툴
- Xilinx Vivado : (美) AMD사의 FPGA용 IDE
- EDA Playground : 웹 상에서 Logic Simulation을 할 수 있는 무료 웹 서비스
- WSL : Windows상에서 Linux를 편리하게 사용할 수 있게 해주는 기능
- Visual Studio Code : 여러분의 수명을 늘려줄 똑똑한 Editor Program
- Git : 여러분의 프로젝트 관리와 협업을 도와줄 Source Control Management
- [GitHub](https://github.com/) : Git 저장소를 Cloud Server에서 운영하는 오픈소스 덕후들의 성지

표준 셀은 GPDK045(`gsclib045`) 45 nm 교육용 라이브러리를 사용해요.
