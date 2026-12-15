# PSoC 5LP – Real-Time FFT Spectrum Analyzer

An embedded frequency-domain analysis system developed using the **Infineon/Cypress PSoC 5LP**, combining high-speed signal acquisition, custom fixed-point FFT computation, and a Python-based desktop interface for real-time spectrum monitoring.

The design integrates hardware-level ADC sampling, DMA-assisted data movement, and a dual-channel interleaving technique to improve acquisition throughput. Processed spectral data is transferred over UART to a PC application for visualization and measurement.

## Project Demonstration

![PSoC FFT Spectrum Analyzer GUI](Captures/FFT_App_Capture_2026-12-11_16-01-34.png)

## Project Overview

The system follows an embedded-to-desktop processing architecture:

1. **Signal Acquisition:** Analog input signals are sampled using two SAR ADCs configured for interleaved operation.
2. **Data Management:** DMA handles sample transfers to memory, minimizing processor involvement during acquisition.
3. **Frequency Analysis:** A custom 128-point fixed-point FFT extracts the frequency components of the acquired signal.
4. **Data Transmission:** Computed spectral information is formatted into UART packets and transmitted to the PC.
5. **Visualization:** A Python application decodes incoming packets and displays the spectrum with configurable analysis settings.

## Design Features

### Embedded Firmware
- Custom implementation of a 128-point real-input fixed-point FFT.
- Dual-SAR-ADC interleaving for increased aggregate sampling throughput.
- DMA-assisted acquisition using circular buffers.
- Configurable ADC resolution supporting 8-bit, 10-bit, and 12-bit operation.
- Multiple windowing techniques: Rectangular, Hann, Hamming, Blackman, and Flat Top.
- Selectable DC-removal methods and configurable Butterworth low-pass filtering.
- DMA-driven UART communication with adjustable transmission decimation.

### Desktop Spectrum Analyzer
- Live frequency-spectrum plotting using PyQt5 and PyQtGraph.
- Hardware streaming and standalone simulation modes.
- Multiple spectrum visualization styles and display themes.
- Frequency and amplitude measurement utilities.
- Peak-frequency identification and spectral component analysis.
- Runtime adjustment of acquisition and signal-processing parameters.
- Monitoring of embedded spectrum generation and PC reception rates.

## Hardware and Development Environment

| Component | Specification |
|---|---|
| Development board | CY8CKIT-059 |
| Microcontroller | PSoC 5LP (CY8C5888LTI-LP097) |
| Embedded IDE | PSoC Creator 4.4 |
| Firmware language | Embedded C |
| FFT implementation | 128-point fixed-point |
| Data acquisition | Dual SAR ADC with DMA |
| Communication | UART over KitProg USB |
| Desktop application | Python 3 |
| GUI framework | PyQt5, PyQtGraph |

## Repository Layout

```text
PSoC-Based-FFT-Spectrum-Analyzer/
│
├── FFT_Spectrum_Analyzer_Interleaving/
│   ├── FFT_Spectrum_Analyzer_Final.cywrk
│   └── Design01.cydsn/
│       ├── TopDesign/
│       └── myProject/
│           ├── Source Files/
│           └── Header Files/
│
├── spectrum_analyzer_ADC.py
├── requirements.txt
│
├── Captures/
│   ├── FFT_App_Capture_*.png
│   └── FFT_Screenshots.txt
│
├── Report/
│   └── FFT_Spectrum_Analyzer_Project_Report.pdf
│
├── 8Bit_Timings.png
├── 10Bit_Timings.png
├── 12Bit_Timings.png
└── Rates.xlsx
```

## Getting Started

### 1. Embedded Setup
- Install PSoC Creator 4.4.
- Open the workspace `FFT_Spectrum_Analyzer_Final.cywrk`.
- Build the `Design01` project.
- Connect the CY8CKIT-059 board and program the device.

### 2. Python Environment

Python 3.10 or newer is recommended.

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it using Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch the application:

```bash
python spectrum_analyzer_ADC.py
```

Select the appropriate COM port and baud rate to establish communication with the PSoC board. The application also supports simulation without physical hardware.

## Performance Evaluation

The implementation was evaluated across different ADC resolutions, sampling frequencies, and UART transmission configurations.

The measurements include:
- FFT execution time for different ADC resolutions.
- Embedded spectrum generation rate.
- UART transmission overhead.
- Sampling-frequency and throughput characteristics.
- Effect of transmission decimation on PC-side data reception.

### Execution Timing Measurements

The following captures show the measured execution timings for different ADC resolutions.

**8-bit ADC configuration**

![8-bit timing measurements](8Bit_Timings.png)

**10-bit ADC configuration**

![10-bit timing measurements](10Bit_Timings.png)

**12-bit ADC configuration**

![12-bit timing measurements](12Bit_Timings.png)

## Documentation and Demonstrations

- **Project Report:** Detailed documentation of the system architecture, implementation, testing methodology, and experimental results is available in `Report/`.
- **GUI Captures:** The `Captures/` directory contains spectrum visualization results for different input signals and operating configurations.
- **Performance Data:** Timing captures and sampling-rate measurements are included in the repository.

## Contributors

- **Shudharshan A** — IMT2023602
- **Vaikunth R** — IMT2023566

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.

Copyright (c) 2026 Shudharshan A and Vaikunth R.
