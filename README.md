
# Design & Develop Of an Adaptive Batteryless IOT System Using Multi- Source Engergy Harvesting 

<p align="center">
  <b>A Research-Oriented Approach to Energy Harvesting, Supercapacitor Monitoring and Predictive Analytics</b>
</p>

## 1. Overview

This repository presents a research-oriented Batteryless Internet of Things (IoT) system that explores renewable energy harvesting and machine learning-based prediction of supercapacitor voltage.

The proposed system investigates the integration of solar and piezoelectric energy harvesting with an ESP32-based IoT architecture. Machine learning models are developed to predict the next-step supercapacitor voltage using environmental, energy-generation, and system-operating parameters.

The initial machine learning experiments use a synthetic dataset containing 200,000 records. These experiments establish a baseline for future evaluation using real-world hardware measurements.

## 2. Research Objectives

- Explore batteryless IoT system architecture using solar and piezoelectric energy harvesting.
- Analyze energy-generation and consumption patterns.
- Investigate supercapacitor voltage behaviour.
- Develop machine learning models for next-step voltage prediction.
- Compare predictive performance against a persistence baseline.
- Establish a foundation for future hardware-based validation.

## 3. Proposed System Architecture

The proposed architecture consists of the following components:

| Component | Description |
|---|---|
| ESP32 DevKit V1 | Main IoT controller |
| DHT22 | Temperature and humidity monitoring |
| Solar Energy Harvester | Primary energy source |
| Piezoelectric Harvester | Supplementary energy source |
| Supercapacitor | Energy storage |
| Wi-Fi | Wireless communication |
| Machine Learning | Predictive voltage analysis |

### System Workflow

```text
Solar Energy ──────────┐
                       │
Piezoelectric Energy ──┤
                       ▼
                Energy Management
                       │
                       ▼
                Supercapacitor
                       │
                       ▼
                 ESP32 DevKit
                       │
              ┌────────┴────────┐
              ▼                 ▼
          DHT22 Sensor       Wi-Fi
              │                 │
              └────────┬────────┘
                       ▼
                 Data Collection
                       │
                       ▼
                Machine Learning
                       │
                       ▼
             Next-Step Voltage
                  Prediction
```

*Note: This represents the proposed architecture. The synthetic-data experiments are not equivalent to a completed hardware validation.*

## 4. Dataset Description

The initial experiments use a synthetic dataset containing approximately 200,000 records.

**Dataset characteristics:**
- Records: 200,000
- Sampling interval: 1 minute
- Data type: Lab Practical ( Implement)
- Prediction target: Next-minute supercapacitor voltage

### Major Parameters

- Temperature
- Relative humidity
- Solar irradiance
- Solar voltage and current
- Solar power
- Piezoelectric peak voltage
- Piezoelectric current
- Estimated piezoelectric power
- Supercapacitor voltage
- ESP32 supply voltage
- ESP32 current
- Estimated load power
- Wi-Fi status
- Charging status
- Operating mode

**Important:** The dataset is synthetic and intended for model development and experimentation. It must not be interpreted as measured hardware performance.

## 5. Machine Learning Methodology

The research workflow includes:

1. Dataset loading and inspection
2. Data preprocessing
3. Exploratory data analysis
4. Feature engineering
5. Chronological train-test splitting
6. Persistence baseline evaluation
7. Random Forest regression
8. XGBoost regression
9. Hyperparameter experimentation
10. Model evaluation and comparison
11. Residual analysis
12. Feature importance analysis
13. Actual versus predicted visualization
14. Model saving

### Prediction Target

The model predicts the supercapacitor voltage at the next time step:

`target_voltage = supercapacitor_voltage.shift(-1)`

### Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R²)

## 6. Experimental Results

The following results were obtained from the synthetic-data experiments.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Random Forest (Original) | 0.000323 | 0.000421 | 0.999991 |
| Random Forest (Optimized) | 0.000331 | 0.000429 | 0.999991 |
| XGBoost (Original) | 0.000546 | 0.000805 | 0.999969 |
| XGBoost (Optimized) | 0.000998 | 0.001592 | 0.999877 |

The original Random Forest configuration achieved the lowest MAE and RMSE among the four reported machine learning configurations.

**Research note:** These results must also be interpreted alongside the persistence baseline. The high R² values may partly reflect the temporal continuity of supercapacitor voltage and the synthetic data-generation assumptions. They do not establish real-world predictive accuracy.

## 7. Repository Structure

```text
batteryless-iot-ml-research/
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── README.md
│
├── results/
│   └── model_comparison.csv
│
├── src/
│   └── README.md
│
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md
│
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
└── .gitignore
```

## 8. Installation

Clone the repository:

```bash
git clone https://github.com/UTKRISHT-ICS52/batteryless-iot-ml-research.git
```

Navigate into the project directory:

```bash
cd batteryless-iot-ml-research
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## 9. Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- ESP32
- IoT and Energy Harvesting

## 10. Research Limitations

The current experimental results have the following limitations:

- Experiments are based on synthetic data.
- Hardware-based validation has not yet been established.
- Energy-harvesting behaviour requires calibration using actual measurements.
- Supercapacitor charging and discharging dynamics require physical validation.
- Chronological holdout evaluation should be supplemented with walk-forward validation.
- High predictive performance on synthetic data should not be generalized to real hardware.


## 11. License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

## 12. Citation

If you use this repository in academic or research work, please cite it as:

```text
Patel, Utkrisht (2026).
Batteryless IoT Energy Harvesting and Machine Learning-Based
Voltage Prediction.
GitHub Repository.
```

## 13. Author

**Utkrisht Patel**

Researcher | Machine Learning | IoT 

- GitHub: https://github.com/UTKRISHT-ICS52
- LinkedIn: www.linkedin.com/in/utkrisht-patel2007

---

<p align="center">
  <b>Research • Experimentation • Innovation</b>
</p>

