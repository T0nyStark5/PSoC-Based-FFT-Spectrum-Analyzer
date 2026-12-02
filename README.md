# PSoC-Based FFT Spectrum Analyzer

A real-time embedded spectrum analyzer built on the PSoC 5LP, featuring a custom fixed-point 128-point FFT, DMA-based ADC acquisition, dual-ADC interleaving for high-speed sampling, and a Python-based spectrum visualization interface.

## Overview

The project implements an embedded signal-processing pipeline that acquires analog signals, computes their frequency-domain representation and streams spectrum data to a PC for visualization.

The hardware architecture uses two interleaved ADCs in the PSoC TopDesign to extend sampling-frequency support up to 1.2 MSPS.

## Key Features

### 1. Embedded Signal Acquisition
- Implemented ADC-based signal acquisition on the PSoC 5LP.
- Used DMA-based data transfers to acquire sample blocks with reduced CPU intervention.
- Extended sampling support up to 1.2 MSPS using dual-ADC interleaving in the PSoC TopDesign.

### 2. Fixed-Point FFT Processing
- Implemented a custom 128-point fixed-point FFT for real-valued input signals.
- Incorporated configurable FFT window functions, including Hann, Hamming, Blackman, Flat Top and Rectangular windows.
- Implemented configurable DC handling and digital low-pass filtering.
- Computed frequency-domain magnitudes for spectrum analysis.

### 3. PC-Based Visualization
- Developed a Python GUI using PyQt5 and PyQtGraph for real-time spectrum visualization.
- Implemented UART-based communication between the PSoC and PC.
- Added runtime configuration of sampling frequency, FFT window, DC handling and low-pass filter parameters.

## Tools and Technologies

- **Microcontroller:** PSoC 5LP
- **Embedded Development:** PSoC Creator, C
- **Signal Processing:** Fixed-Point FFT, Digital Filtering, ADC Acquisition
- **Hardware Architecture:** Dual-ADC Interleaving, DMA
- **Communication:** UART
- **PC Interface:** Python, PyQt5, PyQtGraph, NumPy

## Project Scope

This repository currently provides the project overview and documentation. Implementation source files and supporting resources are not included.
