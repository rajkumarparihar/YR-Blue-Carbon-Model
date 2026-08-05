# Project YR-Blue:The Scalable Future of Marine Carbon

**A Scalable Blue Carbon Restoration Framework**
*Created for Yamaha Motor Corporation (Yamaha Rightwaters)*

## Executive Summary
This repository contains the technical architecture for **Project YR-Blue: The Scalable Future of Marine Carbon**, an initiative designed to accelerate Yamaha’s 2035 Carbon Neutral mandate. By transitioning from manual, labor-intensive seagrass restoration to an autonomous, mechanized deployment model using Yamaha robotics, this project transforms coastal carbon offsets from a capital expense into a self-sustaining asset class.

The codebase provides a complete end-to-end evaluation tool: mapping physical coastal hazards, projecting the Net Present Value (NPV) of Voluntary Carbon Market (VCM) offsets, and simulating the operational efficiency of Yamaha’s *Water Strider* surface vessel.

## Repository Architecture
```text
Project_YR-Blue/
│
├── data/                  # Geospatial data, bathymetry, and financial NPV metrics
├── notebooks/             # Python Jupyter notebooks (Suitability Engine, Financial NPV Profit Path & Simulator)
├── README.md              # Project documentation
├── requirements.txt       # Python package dependencies
└── report.pdf             # Final project report

The analysis is divided into three modular Jupyter Notebooks, focusing on distinct risk and operational factors:

### 1. `01_Geospatial_Suitability_Engine.ipynb`
*   **Purpose:** Mitigates deployment risk by identifying safe coastal zones.
*   **Function:** Utilizes OpenStreetMap (`osmnx`) and NOAA data to map commercial shipping lanes, industrial ports, and environmental baselines. It outputs a "Risk Density Score" and generates a Random Forest classification model to identify future global expansion sites based on optimal environmental parameters (depth, sea surface temperature, and hazard clearance).

### 2. `02_Financial_NPV_Profit_Path.ipynb`
*   **Purpose:** Models the business case and commercial scalability.
*   **Function:** Dynamically calculates the 10-year Net Present Value (NPV) and break-even timelines across multiple deployment scales (e.g., 100-hectare pilot vs. 1,000-hectare commercial phase). It incorporates strict risk adjustments, including extreme weather crop-loss discounts and a 15% OpEx baseline for saltwater robotic maintenance.

### 3. `03_Robotic_Deployment_Simulator.ipynb`
*   **Purpose:** Proves the operational viability of Yamaha's proprietary tech.
*   **Function:** Simulates the time-efficiency and deployment capabilities of the Yamaha *Water Strider* unmanned surface vessel against traditional manual diving. Models physical constraints such as shallow-water operational draft (5 cm capability) and scaling timeframes.

## Data Security & Coordinate Handling
To comply with non-disclosure agreements regarding active pilot locations, **exact GPS coordinates have been scrubbed from this repository.** 

Reviewers running these notebooks locally must create a `config.py` file in the root directory containing the authorized deployment coordinates. This file is intentionally added to `.gitignore` to prevent public exposure.

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/rajkumarparihar/YR-Blue-Carbon-Model.git](https://github.com/rajkumarparihar/YR-Blue-Carbon-Model.git)
   cd YR-Blue-Carbon-Model

## Author

*   **Raj Kumar Parihar** 
    Gradute Student - MS in Analytics, Georgia Tech

## Acknowledgement
*  Special thanks to Joshua and the Yamaha Motor Corporation / Yamaha Rightwaters team for their industry guidance, transparency, and sponsorship, as well as the faculty and advisors at the Georgia Tech Ray C. Anderson Center for Sustainable Business for their ongoing support.    