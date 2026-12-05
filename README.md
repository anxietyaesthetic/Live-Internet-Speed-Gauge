# 📶 Live Internet Speed Gauge

A lightweight Python utility that measures your internet download speed and renders the result as an interactive radial gauge using Plotly.

## Description

**Live Internet Speed Gauge** connects to an optimal Speedtest server, measures downstream throughput in bits per second (`bps`), converts the result into megabits per second (`Mbps`), and launches an interactive **Plotly gauge indicator** directly from your script.

---

## How It Works

```text
  [ Python Script ]
         │
         ├──► 1. speedtest.Speedtest()
         │         ├─ Finds optimal Speedtest server
         │         ├─ Runs downstream bandwidth test
         │         └─ Returns raw throughput in bits/sec (bps)
         │
         ├──► 2. Unit Conversion
         │         └─ bits/sec ÷ 1,000,000 (1e6) ──► Mbps (rounded to 2 decimals)
         │
         └──► 3. plotly.graph_objects.Indicator
                   ├─ mode="gauge+number"  ──► Radial gauge + numeric readout
                   ├─ axis.range=[0, 300]  ──► 0 to 300 Mbps scale
                   └─ fig.show()           ──► Opens interactive chart in browser
