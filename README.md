# 📡 Wi-SUN FSK Network Analysis Dashboard

> **Basketball Court Street - RF propagation study along IIITH Campus Road**

![Wi-SUN](https://img.shields.io/badge/Wi--SUN-FSK-00f5ff?style=for-the-badge)
![Locations](https://img.shields.io/badge/Nodes-8-ff00ff?style=for-the-badge)
![Data Points](https://img.shields.io/badge/Samples-269-00ff88?style=for-the-badge)

## 🎯 Project Overview

This dashboard visualizes RF signal propagation characteristics of a **Wi-SUN FSK (Frequency Shift Keying)** network deployed for smart grid/IoT applications. Data was collected from **8 measurement points** spaced 10m apart along the IIITH campus road.

## 📊 Key Metrics Analyzed

| Metric | Description | Range Observed |
|--------|-------------|----------------|
| **RSSI** | Received Signal Strength Indicator | -75 to -95 dBm |
| **SNR** | Signal-to-Noise Ratio | 2.4 to 8.9 dB |
| **PER** | Packet Error Rate | 9.7% to 28.6% |
| **Coverage Probability** | % samples above -90dBm threshold | 37% to 100% |
| **Fade Margin** | Buffer above receiver sensitivity | 9.0 to 21.3 dB |
| **Jitter** | Signal stability (std deviation) | 1.0 to 2.28 dB |

## 🔬 Key Findings

1. **Effective Range**: ~70-80m before signal degradation becomes critical
2. **Best Node**: Location 4 (lowest PER at 9.7%, strong RSSI)
3. **Edge Nodes**: Locations 7 & 8 show Grade D performance with reduced coverage
4. **NLOS Impact**: Locations 9-17 experienced complete signal loss due to tree/building obstructions

## 📈 Visualizations Included

- 🌊 **RSSI Signal Propagation Map** - Signal decay with min/max envelope
- 🏆 **Link Quality Grades** - A/B/C/D classification per location
- 📉 **Signal Decay Curve** - Distance vs RSSI with coverage-sized markers
- ⚠️ **Packet Error Rate** - Color-coded reliability analysis
- 🎯 **Coverage Probability** - Threshold-based connectivity assessment
- 📊 **SNR Distribution** - Noise floor analysis
- 🕸️ **Multi-Metric Radar** - Comparative location analysis
- 〰️ **Signal Jitter** - Stability over time
- 🛡️ **Fade Margin Analysis** - Link budget with triple-axis view

## 🚀 Quick Start

```bash
# Local preview
cd Dashboard
python3 -m http.server 8080
# Open http://localhost:8080
```

## 📁 Data Source

- **Files**: `Location1.csv` through `Location 8.csv`
- **Columns**: timestamp, temp, humidity, RSSI, SNR, packet_counter, link_quality, distance
- **Collection**: Street-level measurements, ~30 samples per location

## 🛠️ Tech Stack

- **Plotly.js** - Interactive charts
- **Google Fonts** - Orbitron & Rajdhani
- **Pure HTML/CSS/JS** - No build step required

---

<p align="center">
  <b>IIITH Research Project</b><br>
  Wi-SUN FSK Network Performance Analysis
</p>
