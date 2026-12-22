# Basic SoC Implementation

**교수님과 함께한 SoC 설계 수업(SoC 102)에서 Verilog RTL 설계부터 배치배선(PnR)까지 실습한 기록입니다.**

수업에서는 SoC를 이루는 기본 회로를 Verilog로 설계하고, 현업에서 쓰는 Cadence 툴로 시뮬레이션, 합성, 배치배선을 차례로 실습했습니다. 배운 과정은 Tiny Project인 **3-bit Modulo-6 Down Counter**에 처음부터 끝까지 적용했고, 수업 후에는 방학 과제로 기초 논리회로를 다시 설계하며 복습했습니다.

| 항목 | 내용 |
| --- | --- |
| 과정 | SoC 102: Design (수업 실습 및 방학 과제) |
| 기간 | 2026.07 수업, 2026.08 방학 과제 |
| 언어 | Verilog HDL, Tcl, Makefile |
| 툴 | Cadence Xcelium 22.03 (시뮬레이션), Genus 22.17 (합성), Innovus 22.17 (PnR) |
| 공정 라이브러리 | GPDK045 / gsclib045 (45 nm 교육용) |

<p align="center">
  <img src="0_DOCS/images/layout.png" width="520" alt="counter6_down 배치배선 레이아웃"><br>
  <em>counter6_down의 배치배선 결과 (Innovus)</em>
</p>

## 수업에서 배운 내용

| 단계 | 수업 내용 | 실습 결과 |
| --- | --- | --- |
| 1. 개발 환경 | Linux와 CLI 사용법, Git/GitHub로 결과물 관리 | 이 저장소 |
| 2. SoC 구성 블럭 | 조합회로, 순차회로, FSM의 Verilog 모델링과 테스트벤치 작성 | [조합회로](1_RTL/4_COMB_LOGIC), [순차회로](1_RTL/5_SEQ_LOGIC), [FSM](1_RTL/6_FSM) |
| 3. 시뮬레이션 | Xcelium의 컴파일 → Elaboration → 시뮬레이션 흐름, SimVision 파형 확인 | 블럭별 Makefile과 테스트벤치 |
| 4. 논리 합성 | 라이브러리와 SDC 적용, Generic → Map → Opt 3단계 합성, 리포트 읽기 | [블럭별 Netlist와 리포트](3_SYN/5_SYN) |
| 5. 배치배선 | MMMC 설정, Floorplan, 전원 배선, 배치, CTS, 라우팅, DRC/Connectivity 검증 | [샘플 카운터와 Tiny Project](5_APR/7_APR) |
| 6. Tiny Project | 1~5단계를 하나의 설계에 적용 | [`counter6_down`](1_RTL/2_TINY_PROJECT) |

배치배선은 수업에서 제공한 8-bit 샘플 카운터로 먼저 연습했고, 이때는 DRC 위반 없이 마쳤습니다. 이어서 같은 과정을 Tiny Project에 적용했습니다.

## Tiny Project: 3-bit Modulo-6 Down Counter

`i_en`이 1이면 5 → 4 → 3 → 2 → 1 → 0을 반복하고, 0이면 현재 값을 유지하는 동기식 카운터입니다. 같은 설계를 RTL에서 레이아웃까지 단계별로 구현했습니다.

### 1. RTL 설계

- 동기식 Active-low 리셋이며, 리셋 시 5로 초기화됩니다.
- 3-bit로 표현되지만 쓰지 않는 값(6, 7)에 들어가도 `default` 분기를 통해 다음 카운트에서 5로 복귀합니다.

![RTL 회로도](0_DOCS/images/rtl_schematic.png)

[RTL 코드](1_RTL/2_TINY_PROJECT/counter6_down.v) · [테스트벤치](1_RTL/2_TINY_PROJECT/tb_counter6_down.v)

### 2. 시뮬레이션

리셋, 5 → 0 순환, `i_en = 0`일 때의 값 유지와 이후 재개를 확인했습니다. 아래 파형은 시뮬레이션에서 나온 VCD로 그렸습니다.

![시뮬레이션 파형](0_DOCS/images/waveform.svg)

### 3. 논리 합성

100 MHz(주기 10 ns) 클럭과 slow corner(0.9 V, 125 °C) 조건으로 합성했습니다.

![합성 후 Gate-level 회로도](0_DOCS/images/gate_schematic.png)

| 지표 | 결과 |
| --- | --- |
| 셀 수 | 15개 (Flip-flop 3, 조합 셀 12) |
| 셀 면적 | 35.226 µm² |
| 예상 전력 | 약 1.06 µW |
| Setup slack | +9.218 ns |
| Critical path | `o_count_reg[2]` → `o_count_reg[1]`, 0.675 ns |

[Netlist](3_SYN/5_SYN/2_TINY_PROJECT/outputs/counter6_down_netlist.v) · [합성 리포트](3_SYN/5_SYN/2_TINY_PROJECT/reports)

### 4. 배치배선

Floorplan → Power Ring/Stripe → 배치 → CTS → 라우팅 → Filler 삽입 → 검증 순서로 진행했습니다. 라우팅에는 Timing-driven, SI-driven, Antenna 수정 옵션을 적용했습니다.

| 지표 | 결과 |
| --- | --- |
| Setup WNS (CTS 후) | +9.152 ns, 위반 경로 0개 |
| Max cap / transition / fanout | 위반 0개 |
| 배치 밀도 | 69.6 % |
| Connectivity | 문제 없음 |
| DRC | 전원 링 간격 위반 4개 |

[DRC 리포트](5_APR/7_APR/2_TINY_PROJECT/counter6_down.drc.rpt) · [Connectivity 리포트](5_APR/7_APR/2_TINY_PROJECT/counter6_down.conn.rpt)

**남은 DRC 위반:** 4개 모두 VDD 링과 VSS 링 사이에서 발생했습니다. 두 메탈층(Metal10, Metal11)은 최소 0.2 µm 이상 떨어져야 하고 실습 가이드의 링 간격도 0.2 µm인데, 제 결과에서는 0.1 µm로 나왔습니다. 신호 배선에는 위반이 없으므로, 링 간격 설정을 가이드 값으로 바로잡고 전원 배선부터 다시 진행할 계획입니다.

## 설계한 블럭

### 수업 실습: SoC 구성 블럭

GPIO, 인터럽트, 버스, 레지스터처럼 SoC에서 자주 쓰는 회로를 작은 단위로 설계하고 합성했습니다.

| 블럭 | 기능 | 셀 수 | 면적 (µm²) |
| --- | --- | ---: | ---: |
| [`gpio_mux`](1_RTL/4_COMB_LOGIC/1_MUX) | GPIO 핀 신호를 고르는 4:1 MUX | 1 | 7.182 |
| [`encoder`](1_RTL/4_COMB_LOGIC/2_ENCODER) | 8입력 인터럽트 Priority Encoder | 12 | 19.836 |
| [`bcd_to_7seg`](1_RTL/4_COMB_LOGIC/3_DECODER) | BCD to 7-segment Decoder | 22 | 30.096 |
| [`comparator`](1_RTL/4_COMB_LOGIC/4_COMPARATOR) | 32-bit 크기 비교기 | 137 | 224.694 |
| [`data_bus_driver`](1_RTL/4_COMB_LOGIC/5_THREE_STATE_BUS/1_DATA_BUS_DRIVER) | 8-bit Three-state 버스 드라이버 | 17 | 47.880 |
| [`multiplexed_bus_driver`](1_RTL/4_COMB_LOGIC/5_THREE_STATE_BUS/2_MULTIPLEXED_BUS_DRIVER) | 두 입력이 동시에 켜지면 출력을 끊는 버스 드라이버 | 17 | 49.248 |
| [`bidirectional_bus_driver`](1_RTL/4_COMB_LOGIC/5_THREE_STATE_BUS/3_BIDIRECTIONAL_BUS_DRIVER) | 8-bit 양방향 버스 드라이버 | 16 | 38.304 |
| [`d_latch`](1_RTL/5_SEQ_LOGIC/1_D_LATCH) | D Latch | 1 | 5.472 |
| [`register`](1_RTL/5_SEQ_LOGIC/2_REGISTER) | 비동기 리셋 레지스터 (1-bit + 4-bit) | 5 | 30.780 |
| [`fdivider`](1_RTL/5_SEQ_LOGIC/3_FREQ_DIVIDER) | 분주비를 바꿀 수 있는 클럭 분주기 | 15 | 49.932 |
| [`shift_register_sipo`](1_RTL/5_SEQ_LOGIC/4_SHIFT_REGISTER) | 8-bit 직렬 입력/병렬 출력 시프트 레지스터 | 8 | 49.248 |
| [`simple_register`](1_RTL/5_SEQ_LOGIC/5_REGISTER_MAP) | Write enable이 있는 32-bit 레지스터 | 32 | 262.656 |
| [`FSM` (Mealy)](1_RTL/6_FSM/2_MEALY_MACHINE) | 같은 비트가 3번 이상 연속되는지 검출 | 14 | 33.858 |

### 방학 과제: 기초 논리회로

수업에서 익힌 과정을 반복하며 디지털 논리의 기초를 다졌습니다.

- [**조합회로 23종**](1_RTL/1_TASK/1_LOGIC_CIRCUIT/1_Comb_logic): 가산기, Carry Lookahead, BCD 가산기, 곱셈기, 비교기, 디코더, 인코더, MUX. 대부분 Gate-level, Dataflow, Behavioral 세 방식으로 작성했습니다.
- [**순차회로 14종**](1_RTL/1_TASK/1_LOGIC_CIRCUIT/2_Seq_logic): Latch, D/JK/T Flip-flop, Sequence Detector FSM. 14종 모두 테스트벤치를 만들고 합성했습니다.

## 실습하며 만난 문제

### Moore FSM이 합성되지 않는 문제

출력 방식을 달리한 Moore FSM 3종 가운데 `FSM1`과 `FSM2`가 합성에서 `Unsynthesizable Process (CDFG-364)` 오류로 멈췄습니다. 시뮬레이션은 오류 없이 끝났지만, 다음 상태(`next`)를 정하는 조합 로직이 클럭 `always` 블럭 안에 들어 있습니다. 이 로직을 `always @(*)`로 분리해야 합니다. `FSM3`는 여기에 더해 `state`를 갱신하는 코드도 빠져 있어 함께 고쳐야 합니다. 시뮬레이션이 끝난다고 해서 하드웨어로 만들 수 있는 코드는 아니라는 점을 보여 준 사례입니다.

### 타이밍 경로가 분석되지 않는 문제

공통 SDC는 클럭 포트 이름을 `clk`로 가정하는데, 기초 순차회로는 `i_Clk` 등, 분주기는 `clk_in`을 씁니다. 그래서 클럭이 정의되지 않았고 타이밍 리포트에 분석된 경로가 없었습니다. 설계별 SDC가 필요합니다.

## 다음 단계

- [ ] 전원 링 간격을 0.2 µm 이상으로 고쳐 DRC 위반 해결
- [ ] Moore FSM의 상태 로직을 분리하고 다시 합성
- [ ] 설계별 SDC 작성과 타이밍 재분석
- [ ] 실습 가이드의 Conformal LEC 과정으로 RTL과 Netlist의 등가성 검증
- [ ] GDSII 출력

## 저장소 구조

```text
Basic_SoC_Implementation
├── 0_DOCS   README 이미지
├── 1_RTL    Verilog RTL, 테스트벤치 (1_TASK: 방학 과제)
├── 2_SIM    방학 과제 시뮬레이션
├── 3_SYN    라이브러리, SDC, Genus 스크립트와 합성 결과
├── 4_EC     등가성 검증 (예정)
└── 5_APR    물리 라이브러리, 입력 Netlist, Innovus 작업 결과
```

<details>
<summary><b>실행 방법</b></summary>

Cadence 툴과 라이선스가 설치된 Linux 환경이 필요합니다.

**경로 설정** — 스크립트에 작업 서버의 절대 경로가 들어 있으므로, 저장소 최상위 폴더에서 먼저 실행합니다.

```bash
grep -rl '/home/hah013/' --include='my_syn.tcl' --include='sample.view' . | xargs sed -i -E "s#/home/hah013/Basic_SoC_Implemene?tation#$PWD#g"
```

**시뮬레이션**

```bash
cd 1_RTL/2_TINY_PROJECT && make all
```

**합성**

```bash
cd 3_SYN/5_SYN/5_SEQ_LOGIC/4_SHIFT_REGISTER && mkdir -p outputs reports && genus -files my_syn.tcl
```

**배치배선** — GUI와 명령어로 진행했습니다. 명령 기록은 [`innovus.cmd`](5_APR/7_APR/2_TINY_PROJECT/innovus.cmd)에 있습니다.

</details>
