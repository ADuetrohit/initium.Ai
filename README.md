# 🌫️ AERIS – Smart Air Quality Monitoring System

## 🚀 Overview

**AERIS** is an advanced, ESP32-based air quality monitoring system designed to track real-time environmental conditions and predict future air quality trends using intelligent data analysis.

It goes beyond basic monitoring by combining **multi-gas sensing**, **cloud integration**, and **AI-based prediction models** to provide actionable insights and safety recommendations.


## 🧠 Key Features

* 📡 **Real-Time Monitoring** of multiple air quality parameters
* 🧪 Detects gases including:

  * CO₂ (Carbon Dioxide)
  * NO (Nitric Oxide)
  * SO₂ (Sulphur Dioxide)
  * VOCs (Volatile Organic Compounds)
  * PM2.5 (Particulate Matter)
* 🌡️ Measures **Temperature & Humidity**
* ☁️ **Cloud Storage Integration** for continuous data logging
* 🌐 **Custom Web Dashboard** (Deployed Website, not basic UI)
* 🤖 **AI Predictive Model**

  * Forecasts AQI trends
  * Helps in early warnings
* ⚠️ **Precaution System**

  * Suggests safety measures based on air quality
* 🔧 **Sensor Calibration & Filtering**

  * Ensures stable and reliable readings


## 🛠️ Hardware Components

* ESP32 Microcontroller
* MQ Series Gas Sensors
* Temperature & Humidity Sensor (e.g., DHT11/DHT22)
* Power Supply Module
* Supporting circuitry (resistors, connectors, etc.)


## 💻 Software & Technologies

* Embedded C / Arduino Framework
* ESP32 Wi-Fi Connectivity
* Cloud Platform (for data storage)
* Web Development (Dashboard UI)
* Machine Learning Model (for AQI prediction)


## 🌐 System Architecture

1. Sensors collect environmental data
2. ESP32 processes and filters the readings
3. Data is transmitted to the cloud
4. Web dashboard visualizes real-time values
5. AI model predicts future AQI trends
6. System suggests precautions based on analysis


## 📊 Parameters Monitored

* Air Quality Index (AQI)
* PM2.5 Levels
* CO₂ Concentration
* NO & SO₂ Levels
* VOC Levels
* Temperature
* Humidity


## ⚙️ Working Principle

The system continuously reads data from multiple sensors and applies calibration techniques to reduce noise.
The processed data is sent to a cloud server where it is stored and analyzed.
A machine learning model uses this data to predict future air quality trends, allowing proactive decision-making.


## 🎯 Applications

* Smart Cities
* Industrial Pollution Monitoring
* Indoor Air Quality Management
* Environmental Research
* Health & Safety Systems

## 🏆 Highlights

* End-to-end system: Hardware + Software + AI
* Real-world deployment with live dashboard
* Predictive analytics, not just monitoring
* Scalable and cost-effective solution

## 📌 Future Improvements

* Mobile App Integration
* Advanced AI Models for higher accuracy
* Integration with IoT automation systems
* Alert systems (SMS/Push Notifications)



**Rohit R. Nalbuga**
Electronics & Telecommunication Engineering


