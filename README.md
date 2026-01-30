# 🚗 Electric Vehicle Routing Optimization (EVRP)

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org)
[![OR-Tools](https://img.shields.io/badge/Google_OR--Tools-green.svg)](https://developers.google.com/optimization)

> **Intelligent route optimization for electric vehicles** considering battery constraints, charging stations, and energy consumption.

## 📋 Overview

This project solves the **Electric Vehicle Routing Problem (EVRP)**, optimizing travel routes for electric vehicles with limited battery capacity, charging station networks, and real-world constraints. The system helps maximize range efficiency while minimizing travel time and charging costs.

## 📁 Project Structure

| File | Description |
|------|-------------|
| **`Sol_algo_non_optimale.ipynb`** | Baseline solution using greedy heuristics |
| **`Sol_algo_optimale.ipynb`** | Optimized solution using advanced algorithms |
| **`los_angeles.csv`** | Dataset containing LA charging stations and road network |

## 🎯 Problem Features

### **Constraints Modeled**
- 🔋 **Battery Capacity**: Limited energy storage per vehicle
- ⚡ **Charging Stations**: Strategic locations for recharging
- 📏 **Energy Consumption**: Variable based on distance and conditions
- ⏰ **Time Windows**: Delivery or service time constraints
- 💰 **Charging Costs**: Variable pricing at different stations

### **Optimization Objectives**
- Minimize total travel distance
- Reduce total travel time
- Optimize charging costs
- Maximize battery efficiency
- Balance route distribution

## 🛠️ Algorithms Implemented

### **Non-Optimal Solution** (`Sol_algo_non_optimale.ipynb`)
- **Greedy Heuristic**: Nearest neighbor approach
- **Basic Charging Logic**: Simple battery management
- **Deterministic Routing**: Fixed rules without optimization

### **Optimal Solution** (`Sol_algo_optimale.ipynb`)
- **Constraint Programming**: OR-Tools based optimization
- **Dynamic Programming**: Energy-aware route planning
- **Integer Linear Programming**: Mathematical optimization
- **Advanced Charging Strategy**: Optimal station selection

## 📊 Dataset: `los_angeles.csv`

### **Data Structure**
```csv
station_id,latitude,longitude,station_type,charging_speed_kw,availability,cost_per_kwh,address
