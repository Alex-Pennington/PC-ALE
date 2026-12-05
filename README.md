# PC-ALE 2.0 - Open Source ALE for Amateur Radio

> ## ➡️ The new work is MARSCOM APP
> **Current ALE development has moved to MARSCOM APP, the MARS Amateur Radio Communication Appliance.**
>
> - **Start here:** [marscom.app](https://marscom.app)
> - **Project index:** [mars-suite](https://github.com/Alex-Pennington/mars-suite)
> - **Questions and issues:** [mars-suite issues](https://github.com/Alex-Pennington/mars-suite/issues)
>
> PC-ALE is where this ALE work started (December 2025). [dl3hc/openALE](https://github.com/dl3hc/openALE) began as a fork of it, and the MARSCOM APP station uses openALE for ALE receive. The rest of this page describes PC-ALE as it was.

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)]() [![Tests](https://img.shields.io/badge/tests-91%2F91%20passing-brightgreen)]() [![C++17](https://img.shields.io/badge/C%2B%2B-17-blue)]() [![License](https://img.shields.io/badge/license-MIT-blue)]()

**Repository:** https://github.com/Alex-Pennington/PC-ALE  
**Author:** Alex Pennington, AAM402/KY4OLB  
**License:** MIT

A modern, production-ready C++17 clean-room implementation of **MIL-STD-188-141B Automatic Link Establishment (ALE)** and **FED-STD-1052 ARQ** for HF radio systems.

---

## 🎯 Project Philosophy

This implementation is built **entirely from public MIL-STD specifications**, not derived from proprietary source code. Reference implementations are analyzed only for validation and understanding expected behavior, following clean-room engineering principles.

**Key Principles:**
- ✅ Specification-first development
- ✅ Modern C++17 standard library usage
- ✅ Comprehensive unit testing (100% pass rate)
- ✅ Zero dependencies on legacy code
- ✅ Cross-platform (Windows, Linux, macOS, Raspberry Pi)
- ✅ Production-ready architecture
- ✅ Community-driven development

---

## 🚀 Quick Start

### Build
```bash
git clone https://github.com/dl3hc/PC-ALE.git
cd PC-ALE
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --verbose
```

### Optional: Hamlib (Radio CAT/PTT)

Without Hamlib, all protocol, audio and modem functions work as normal.
`--radio` is then not available.

**Linux:**
```bash
sudo apt install libhamlib-dev
cmake -S . -B build   # detected automatically
cmake --build build
```

**Windows (one time, in the MSYS2 MinGW64 shell):**

Install MSYS2 from https://www.msys2.org/, then in the MinGW64 shell:
```bash
pacman -S git base-devel mingw-w64-x86_64-toolchain automake autoconf libtool
bash scripts/build_hamlib.sh
```

The script clones Hamlib 4.5.2, builds it as a static library and installs
it to `libs/hamlib-built/`. After that, a normal CMake build is enough:

```powershell
mkdir build; cd build; cmake ..; cmake --build .
```

CMake detects `libs/hamlib-built/` automatically and links statically —
no DLLs, no PATH setup needed.

> **End users** do not need to do this themselves — prebuilt binaries
> are provided as a download with every release.

---

## 📡 ale_cli — Usage

### Basics

Each instance starts in idle mode and reacts automatically to calls.
`--call` starts a call at launch; without `--call` the station waits.

```
ale_cli --self ADDR [--call TARGET] [audio options] [radio options] [RX tuning]
```

### Required parameters

| Option | Description |
|--------|-------------|
| `--self ADDR` | Own ALE address (3–15 characters, Basic 38 character set) |

### Audio

| Option | Description |
|--------|-------------|
| `--in-device NAME` | Sound card input (substring of the device name) |
| `--out-device NAME` | Sound card output |
| `--list-devices` | List available audio devices and exit |

### Radio (CAT / PTT)

| Option | Description |
|--------|-------------|
| `--radio hamlib:229:COM3` | IC-7300 over serial port COM3 |
| `--radio hamlib:229:tcp://127.0.0.1:4532` | IC-7300 over a running rigctld |
| `--radio hamlib:2:tcp://127.0.0.1:4532` | `radio_mock.exe` (test without hardware) |

Hamlib model IDs: `rigctl -l` lists all supported devices.

### RX sensitivity (A.5.2.6.3)

| Option | Description |
|--------|-------------|
| `--golay-mode N` | Golay correction strength: 3=3/4 (default), 2=2/5, 1=1/6, 0=0/7 |
| `--unanimous N` | Minimum matching 2/3 votes per word (0–49, default 33) |
| `--adaptive` | Adjust Golay mode and votes automatically to signal quality |
| `--debug-rx` | Print RX level and every decoded word to stdout |

### Other options

| Option | Description |
|--------|-------------|
| `--no-scan` | Skip the scanning section (target station on a fixed channel) |
| `--channels FILE` | Load channel list from an `.ale` file; changes made via CMD are written back automatically |

### Runtime commands (stdin)

While `ale_cli` is running, you can enter commands on stdin:

**Connection control:**

| Command | Description |
|----------|-------------|
| `CMD:CALL ADDR` | Start a connection to ADDR |
| `CMD:AMD TEXT` | Queue an AMD orderwire message for the next call (max. 90 characters) |
| `CMD:TERMINATE` | End the active connection |
| `CMD:REJECT` | Reject an incoming call (TWAS) |
| `CMD:SCAN` | Start scanner mode |
| `CMD:STATUS` | Print the current SM state |
| `CMD:HELP` | Full command list |

**Channel management:**

| Command | Description |
|----------|-------------|
| `CMD:ADD_CHANNEL rx_hz[:tx_hz] [mode] [label]` | Add or overwrite a channel |
| `CMD:DEL_CHANNEL rx_hz` | Remove a channel by RX frequency |
| `CMD:LIST_CHANNELS` | Print the current channel list |
| `CMD:CLEAR_CHANNELS` | Remove all channels |
| `CMD:SAVE_CHANNELS [path]` | Write the channel list to a file |
| `CMD:LOAD_CHANNELS path` | Load the channel list from a file |

**Net management:**

| Command | Description |
|----------|-------------|
| `CMD:ADD_NET name` | Add a net |
| `CMD:DEL_NET name` | Remove a net |
| `CMD:ASSIGN_CHANNEL net id` | Assign a channel ID to a net |
| `CMD:UNASSIGN_CHANNEL net id` | Remove a channel ID from a net |
| `CMD:LIST_NETS` | Print all nets with their assigned channels |

---

## 🔁 Test scenarios

### One-PC test (loopback with VB-Audio CABLE A+B)

```
Terminal 1 (BOB — waits):
  ale_cli --self BOB --in-device "CABLE-A Output" --out-device "CABLE-B Input"

Terminal 2 (SAM — calls):
  ale_cli --self SAM --in-device "CABLE-B Output" --out-device "CABLE-A Input"
  → CMD:CALL BOB
```

CABLE-A carries SAM→BOB, CABLE-B carries BOB→SAM.

### Two-PC test (physical cable or sound card loopback)

```
PC 1 (BOB):  ale_cli --self BOB
PC 2 (SAM):  ale_cli --self SAM
→ Speaker output of PC2 to microphone of PC1 (and the other way round)
→ CMD:CALL BOB in the SAM terminal
```

### Three-terminal test with mock TRX

Tests the full radio control code path (PTT, frequency, mode) without hardware:

```
Terminal 1 — start the mock TRX:
  radio_mock.exe

Terminal 2 — BOB (waits):
  ale_cli --self BOB \
          --in-device "CABLE-A Output" --out-device "CABLE-B Input" \
          --radio hamlib:2:tcp://127.0.0.1:4532

Terminal 3 — SAM (calls):
  ale_cli --self SAM \
          --in-device "CABLE-B Output" --out-device "CABLE-A Input" \
          --radio hamlib:2:tcp://127.0.0.1:4532
  → CMD:CALL BOB
```

Terminal 1 then shows this live:
```
[TRX] Freq  14000.000 kHz
[TRX] Mode  USB  BW=2400 Hz
[TRX] PTT ON  ←── TX
[TRX] PTT OFF ──► RX
```

---

## 📨 AMD — Automatic Message Display (A.5.7.2)

AMD allows short plain ASCII texts to be sent as part of a normal call.
The text appears at the receiver at once — without a full connection
(LINKED state) having to be set up.

### Character set

AMD uses the **Expanded 64 character set** (A.5.7.2.1): capital letters, digits,
space and common special characters (0x20–0x5F).  Lower-case letters are **not**
in the character set.

### Sequence

```
Sender (SAM):                        Receiver (BOB):
  CMD:AMD POSITION 14MHZ             [waiting in scan mode]
  CMD:CALL BOB
    → sends: …TO:BOB  CMD:POS  DATA:ITIO  REP:N 1  DATA:4MHZ  TIS:SAM…
                                     [AM] AMD from SAM: POSITION 14MHZ
                                     [>>] Incoming call from: SAM
                                     [>>] Protocol response in progress...
  ← 3-way handshake runs automatically →
                                     LINK ESTABLISHED  Peer: SAM
```

The AMD text is printed **before** the `on_call_received` message, so that the
operator knows the context before the connection is confirmed.

### Frame structure (MIL-STD-188-141B A.5.7.2.2)

The first AMD word carries the **CMD preamble** (binary 110) with the first 3 characters.
All further words alternate between DATA and REP:

```
CMD(chars 1–3)  DATA(4–6)  REP(7–9)  DATA(10–12)  …  TIS:SAM
```

A maximum of **30 words = 90 characters** per message (A.5.7.2.3, Tm\_max).
The last word is padded automatically with spaces (0x20) if needed.

### Examples

```
# Simple status message (spaces allowed):
CMD:AMD QRV 14250 USB
CMD:CALL BOB

# Position report with coordinates:
CMD:AMD 52N 013E 14250
CMD:CALL HQ

# Without a following connection (AMD only, no link):
# AMD is sent on every channel for as long as CMD:CALL runs (multi-channel retry).
```

### Receive output

```
[AM] AMD from SAM: QRV 14250 USB
[>>] Incoming call from: SAM
```

### Notes

- `CMD:AMD` queues the message and applies to the **next** `CMD:CALL`.
  With multi-channel calling, it is sent again on **every channel**.
  After the call ends (successful or all channels exhausted), it is cleared automatically.
- A new `CMD:AMD` entry overwrites the previous one.
- Characters outside Expanded 64 are replaced by `?`.
- The receiver does **not** need to be in the LINKED state — AMD works
  during the whole handshake phase.

---

## 📻 Channel management

Channels control which frequency (and in which mode) `ale_cli` transmits and receives on.
Without configured channels, the radio stays on the frequency it was on before the start.

### Channel format

```
CMD:ADD_CHANNEL rx_hz[:tx_hz]  [mode]  [label]
```

| Field | Description |
|------|-------------|
| `rx_hz` | RX frequency in Hz (required) |
| `tx_hz` | TX frequency in Hz (optional; 0 or missing = simplex operation) |
| `mode` | Modulation type: `USB` (default), `LSB`, `AM`, `FM`, `CW`, `DATA_USB`, … |
| `label` | Free-text label (optional, any length) |

**Examples:**

```
CMD:ADD_CHANNEL 14250000                          # 14.250 MHz USB simplex
CMD:ADD_CHANNEL 14250000 USB 40m-Calling          # with label
CMD:ADD_CHANNEL 3500000:3600000 LSB 80m-DX        # duplex, RX/TX separate
CMD:ADD_CHANNEL 14074000 DATA_USB FT8             # data mode
```

Each channel automatically gets a **channel ID** (`C-1`, `C-2`, …, similar to the
Annex B table A-XVI) as soon as it is added with `CMD:ADD_CHANNEL` or loaded from a file.
This ID is used to assign channels to a **net** (see below) —
it does not change if the frequency is changed later.

### Non-volatile storage (`.ale` file format)

Channels are stored in a simple text file with the extension `.ale` —
one line per channel, comments start with `#`. The `ID:` marker is
optional when loading (old files without IDs get consecutive IDs
assigned automatically on load) and is always written when saving:

```
# PC-ALE channel list — MIL-STD-188-141B
# ID:id rx_hz tx_hz mode [label]
ID:C-1 14250000 0 USB 40m-Calling
ID:C-2 7100000 0 USB
ID:C-3 3500000 3600000 LSB 80m-DX
ID:C-4 14074000 0 DATA_USB FT8
# NET:name id,id,...
NET:XYZ C-1,C-3
```

### Use with `--channels`

```powershell
# Load at start (the file does not need to exist — it is created on the first save):
ale_cli.exe --self SAM --channels my_channels.ale

# Then add channels at runtime — they are written to my_channels.ale at once:
CMD:ADD_CHANNEL 14250000 USB 40m-Calling
CMD:ADD_CHANNEL 7100000 USB

# Full example with radio:
ale_cli.exe --self SAM \
            --channels my_channels.ale \
            --radio hamlib:229:tcp://127.0.0.1:4532 \
            --in-device "CABLE-B Output" --out-device "CABLE-A Input"
```

When `--channels` is set:
- `CMD:ADD_CHANNEL`, `CMD:DEL_CHANNEL` and `CMD:CLEAR_CHANNELS` write the file automatically.
- `CMD:SAVE_CHANNELS` saves explicitly (even without `--channels`).
- On the next start, all channels are restored at once.

---

## 📡 Net management

A **net** is a named subset of channel IDs (e.g. net `XYZ` →
`{C-1, C-3, C-7}`). Nets are used to work out the right scanning call length
automatically when calling a remote station: `Tsc = C × 2 × Trw`, where `C` is
the number of **scan-capable** (`SCAN=Y`, internally `Channel::enabled`) channels
of the net that the remote station belongs to according to the address book (`CMD:ADD_CONTACT` equivalent
`ALEController::add_contact()`).

```
CMD:ADD_NET XYZ
CMD:ASSIGN_CHANNEL XYZ C-1
CMD:ASSIGN_CHANNEL XYZ C-3
CMD:LIST_NETS
  XYZ: C-1,C-3  [scan=2]
```

Nets are stored in the same `.ale` file together with the channels
(`NET:` lines, see above) and restored on the next start.

If the remote station is not in the address book or not assigned to a net, the
previously configured scanning call length (default: 1 channel) stays unchanged —
the existing behavior of `ale_cli` (`--no-scan`) does not change as a result.

---

## radio_mock — Mock-TRX Server

`radio_mock.exe` implements the Hamlib rigctld network protocol and prints
all CAT commands that `ale_cli` sends in readable form in the terminal — without any hardware.

```bash
radio_mock.exe [port]    # default port: 4532
```

`ale_cli` connects with `--radio hamlib:2:tcp://127.0.0.1:<port>`.
Hamlib model `2` is `RIG_MODEL_NETRIGCTL` — the built-in rigctld client backend.

---

## 📊 Current Status

| Phase | Component | Status |
|-------|-----------|--------|
| 1 | 8-FSK Modem Core | ✅ Complete |
| 2 | Word Structure & Protocol | ✅ Complete |
| 3 | Link State Machine | ✅ Complete |
| 4 | AQC-ALE Extensions | ✅ Complete |
| 5 | FS-1052 ARQ Protocol | ✅ Complete |
| 6 | LQA System | ✅ Complete |
| 7 | Audio I/O (WASAPI/ALEController) | ✅ Complete |
| 8 | Radio CAT / PTT (Hamlib + IRadio) | ✅ Complete |

### Integration Layers — Status

| Module | Purpose | Status |
|--------|---------|--------|
| Audio I/O | WASAPI (Windows); ALSA/CoreAudio planned | ✅ Windows done |
| Radio CAT/PTT | Hamlib backend; `ale_cli --radio` | ✅ Done |
| `radio_mock` | rigctld-compatible test TRX | ✅ Done |
| Qt6 UI | Cross-platform user interface | ❌ Pending |
| SDR Integration | Direct SDR connection (SoapySDR or similar) | ❌ Pending |

---

## 🏗️ Architecture: Protocol Stack + Platform Layer

PC-ALE 2.0 uses a **two-repository architecture**:

```
┌─────────────────────────────────────────────────────┐
│  PC-ALE (This Repository)                           │
│  ┌───────────────────────────────────────────────┐  │
│  │ Layers 3-7: ALE Protocol Stack                │  │
│  │ • FS-1052 ARQ (Layer 4)                       │  │
│  │ • ALE State Machine (Layer 3)                 │  │
│  │ • 2G/AQC Protocol, LQA (Layer 3)              │  │
│  │ • 8-FSK Modem, Golay FEC (Physical)           │  │
│  └───────────────┬───────────────────────────────┘  │
└──────────────────┼──────────────────────────────────┘
                   │ Uses interfaces from
┌──────────────────▼──────────────────────────────────┐
│  PC-ALE-PAL (Platform Abstraction Layer)            │
│  ┌───────────────────────────────────────────────┐  │
│  │ Layers 1-2: Hardware Abstraction Interfaces   │  │
│  │ • IAudioDriver - Sound card I/O               │  │
│  │ • IRadio - Frequency, mode, PTT, power        │  │
│  │ • ITimer - Millisecond timing                 │  │
│  │ • ILogger - Diagnostic output                 │  │
│  │ • IEventHandler - Threading/callbacks         │  │
│  │ • ISIS - Serial communication                 │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
                   │ Implemented by
┌──────────────────▼──────────────────────────────────┐
│  Platform-Specific Repositories (Community)          │
│  • PC-ALE-Linux-DRAWS (ALSA, libgpiod)              │
│  • PC-ALE-Windows (WASAPI, Hamlib)                  │
│  • PC-ALE-RaspberryPi-Bare (Circle framework)       │
│  • PC-ALE-SDR (SoapySDR/UHD implementation)         │
└─────────────────────────────────────────────────────┘
```

**Why Separate Repositories?**
- PC-ALE = **Pure protocol stack** (no OS dependencies)
- [PC-ALE-PAL](https://github.com/Alex-Pennington/PC-ALE-PAL) = **Interface contracts** (what must be implemented)
- Platform repos = **Concrete implementations** (ALSA, WASAPI, etc.)

**This enables:**
- ✅ Same protocol code on Windows, Linux, macOS, bare metal
- ✅ Multiple platforms can be developed in parallel
- ✅ Clean separation: protocol maintainers don't need hardware expertise
- ✅ Community can contribute platform ports without touching core

**Get Started:**
1. Clone PC-ALE (protocol stack) - this repository
2. Clone [PC-ALE-PAL](https://github.com/Alex-Pennington/PC-ALE-PAL) (interfaces)
3. Clone or create a platform implementation (e.g., PC-ALE-Linux-DRAWS)
4. Build and run!

---

## 📐 Layer Details

```
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                         │
│              (User Interface, Message Handling)              │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│                  DATA LINK LAYER (Phase 5)                   │
│     FS-1052 ARQ: Reliable transfer, ACK/NAK, Retransmit     │
│         (Control Frames, Data Frames, CRC-32)                │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│   LQA SYSTEM (Phase 6)  │  LINK ESTABLISHMENT (Phase 3)     │
│   Channel quality       │  State Machine: IDLE→SCANNING→    │
│   Sounding analysis     │  CALLING→HANDSHAKE→LINKED         │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│          PROTOCOL LAYER (Phases 2 & 4)                       │
│   2G ALE Words: Preamble + 21-bit Payload                   │
│   AQC-ALE Extensions: DE fields, CRC, Slotted Response      │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│              PHYSICAL LAYER (Phase 1)                        │
│   8-FSK Modem: 750-2500 Hz, 125 baud, Golay FEC             │
│   FFT Demodulator, Tone Generator, Symbol Decoder           │
└─────────────────────────────────────────────────────────────┘
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for detailed documentation.

---

## 🏆 Key Features

### 8-FSK Modem (Physical Layer)
- FFT-based demodulator with sliding 64-point FFT
- 8 tone generator (750-2500 Hz, 250 Hz spacing)
- Symbol-to-bits decoder with peak detection
- Majority voting (3x redundancy error correction)
- Extended Golay (24,12) encoder/decoder - 3-bit error correction

### Protocol Layer
- Word structure parser (preamble + 21-bit payload)
- Preamble types: DATA, THRU, TO, TWAS, FROM, TIS, CMD, REP
- ASCII-64 character encoding/decoding
- Address book with wildcard matching
- Message assembly and call type detection

### Link State Machine
- 6 states: IDLE, SCANNING, CALLING, HANDSHAKE, LINKED, SOUNDING
- Channel selection, scan list, dwell time management
- Event-driven architecture with callbacks
- Timeout handling (call, link, scan)

### AQC-ALE Extensions
- Data Element extraction (DE1-DE9)
- 16 traffic classes (voice modes, data modes, email)
- Transaction codes (ACK, NAK, TERMINATE)
- CRC-8/CRC-16 orderwire protection
- Slotted response timing (8 slots × 200ms)

### FS-1052 ARQ Protocol
- Selective repeat ARQ with 256-bit ACK bitmap
- CRC-32 frame protection
- Automatic retransmission on timeout/NAK
- Data rates: 75, 150, 300, 600, 1200, 2400, 4800 bps
- Configurable window size and retry limits

### LQA System
- Persistent quality tracking (binary + CSV formats)
- Time-weighted averaging, composite scoring (0-31)
- SNR/BER/SINAD/multipath/noise floor metrics
- Channel ranking and best channel selection
- Sounding analysis and scheduling

---

## 📋 Standards Compliance

| Parameter | Value | Standard |
|-----------|-------|----------|
| **ALE Standard** | MIL-STD-188-141B Appendix A | 2G ALE |
| **ARQ Standard** | FED-STD-1052 | Data Link Protocol |
| **Modulation** | 8-FSK (8 tones) | 750-2500 Hz |
| **Symbol Rate** | 125 baud | 125 symbols/sec |
| **Tone Spacing** | 250 Hz | Narrowband HF |
| **FEC** | Golay (24,12) | 3-bit correction |
| **Sample Rate** | 8000 Hz | Audio sampling |

---

## 🛠️ Libraries

The build produces these static libraries:

| Library | Purpose |
|---------|---------|
| `libale_fsk_core.a` | 8-FSK modulation/demodulation |
| `libale_fec.a` | Golay (24,12) error correction |
| `libale_protocol.a` | Word parsing, messages, addressing |
| `libale_link.a` | ALE state machine |
| `libale_aqc.a` | AQC-ALE protocol extensions |
| `libale_fs1052.a` | FS-1052 ARQ reliable data link |
| `libale_lqa.a` | Link Quality Analysis system |

---

## 🧪 Testing

```bash
cd build
ctest --verbose

# Or run individual test suites:
./test_fsk_core          # Phase 1: FSK modem
./test_protocol          # Phase 2: Protocol parser
./test_state_machine     # Phase 3: State machine
./test_aqc_parser        # Phase 4: AQC-ALE
./test_aqc_crc           # Phase 4: CRC validation
./test_fs1052_frames     # Phase 5: Frame formatting
./test_fs1052_arq        # Phase 5: ARQ state machine
./test_lqa_database      # Phase 6: LQA database
./test_lqa_metrics       # Phase 6: Metrics collection
./test_lqa_analyzer      # Phase 6: Channel analysis
```

---

## 📚 Documentation

- [Architecture](docs/ARCHITECTURE.md) - System design and layers
- [API Reference](docs/API_REFERENCE.md) - Complete API documentation
- [Integration Guide](docs/INTEGRATION_GUIDE.md) - Audio I/O and radio integration
- [MIL-STD Compliance](docs/MIL_STD_COMPLIANCE.md) - Standards compliance matrix
- [Glossary](docs/GLOSSARY.md) - ALE terminology and acronyms
- [Testing Guide](docs/TESTING.md) - Running and writing tests

### Phase Documentation
- [Phase 3: Link State Machine](docs/PHASE3_COMPLETE.md)
- [Phase 4: AQC-ALE Extensions](docs/PHASE4_COMPLETE.md)
- [Phase 5: FS-1052 ARQ](docs/PHASE5_COMPLETE.md)
- [Phase 6: LQA System](docs/PHASE6_COMPLETE.md)

---

## 🤝 Community-Driven Development

This project exists because:
- ION2G has problems and limited development
- PC-ALE 1.x is abandonware
- MARS has excellent tools locked behind membership requirements
- The ham community deserves modern, open, cross-platform ALE software

### Ways to Contribute

| Contribution Type | What It Looks Like |
|-------------------|-------------------|
| **Direct Funding** | Sponsor AI development costs via GitHub Sponsors |
| **AI-Assisted Dev** | Use your own API access to implement features, submit PRs |
| **Testing** | Beta test releases, report bugs, validate on your hardware |
| **Documentation** | Write tutorials, improve guides |
| **Hardware Loans** | Loan radios or SDRs for compatibility testing |
| **OTA Testing** | Participate in on-air interop tests |
| **Code Review** | Review pull requests, audit code quality |

### Funding

AI-assisted development has real compute costs. If you want to support continued development:

| Method | Link |
|--------|------|
| GitHub Sponsors | github.com/sponsors/Alex-Pennington |

---

## 🔧 Requirements

- **C++ Compiler**: C++17 or later (GCC 7+, Clang 5+, MSVC 2017+)
- **CMake**: 3.15 or later
- **Platform**: Windows, Linux, macOS, Raspberry Pi

No external dependencies required for core functionality.

---

## 📄 License

MIT License - See [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

This clean-room implementation references:
- **MIL-STD-188-141B** - Official U.S. Department of Defense specification
- **FED-STD-1052** - HF Radio Data Link Protocol specification
- **LinuxALE** (GPL) - Analyzed for validation purposes only
- **MARS-ALE** - Design patterns studied, no code reused

---

**PC-ALE 2.0** - Professional-grade HF radio ALE implementation  
*Built from specifications, designed for reliability, open to all*

---

*Alex Pennington, AAM402/KY4OLB*  
*Contact: projects@organicengineer.com*  
*GitHub: github.com/Alex-Pennington*
