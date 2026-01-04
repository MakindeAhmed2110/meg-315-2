# Rankine Cycle Calculator

A minimal web application for analyzing thermodynamic properties of the Rankine cycle using Python FastAPI backend and JavaScript frontend.

## Description

This tool calculates and visualizes the Rankine cycle, a fundamental thermodynamic cycle used in power generation. The application computes state properties at key points in the cycle and generates temperature-entropy and pressure-volume diagrams.

## Features

- Input cycle parameters (pressures, temperatures, efficiencies)
- Calculate thermodynamic state properties
- Generate T-s and P-v diagrams
- Display results in tabular format

## Installation

1. Ensure Python 3.9+ is installed
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Run the server:
   ```
   uvicorn main:app --reload
   ```
4. Open browser to `http://127.0.0.1:8000`

## Usage

Enter the required parameters:
- Boiler pressure (bar)
- Condenser pressure (bar)
- Turbine inlet temperature (°C)
- Pump efficiency
- Turbine efficiency

Click Calculate to view results and diagrams.

## Technical Stack

- Backend: FastAPI, CoolProp
- Frontend: HTML, CSS, JavaScript, Plotly.js
- Server: Uvicorn

## Project Structure

```
.
├── main.py              # FastAPI application
├── app/
│   ├── models.py        # Data models
│   └── services/        # Calculation services
├── templates/
│   └── index.html       # Frontend interface
├── static/
│   ├── style.css        # Styling
│   └── script.js        # Client-side logic
└── requirements.txt     # Dependencies
```

## Notes

This project is designed for educational purposes in applied thermodynamics. The calculations use ideal cycle assumptions and thermodynamic property libraries.
