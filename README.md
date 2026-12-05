## Installation & Usage

### 1. Clone the Repository
```bash
git clone [https://github.com/anxietyaesthetic/Live-Internet-Speed-Gauge.git](https://github.com/anxietyaesthetic/Live-Internet-Speed-Gauge.git)
cd Live-Internet-Speed-Gauge
```

### 2. Install Dependencies
```bash
pip install speedtest-cli plotly
```

### 3. Run the Script
```bash
python "Live Internet Speed Gauge.py"
```

## Code Breakdown

| Component | Function / Method | Purpose |
| :--- | :--- | :--- |
| **Speedtest Client** | `speedtest.Speedtest()` | Initializes the client and handles server selection. |
| **Download Test** | `s.download()` | Measures download throughput in **bits per second (`bps`)**. |
| **Mbps Conversion** | `round(... / 1e6, 2)` | Converts `bps` to **megabits per second (`Mbps`)** rounded to 2 decimal places. |
| **Gauge Indicator** | `go.Indicator(...)` | Creates a radial gauge (`0–300 Mbps`) with a numeric value display. |
| **Display** | `fig.show()` | Renders the interactive Plotly figure in your browser or notebook. |
