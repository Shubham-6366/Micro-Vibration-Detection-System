# Micro-Vibration Detection System

## Overview

This project was developed to detect and analyze low-frequency mechanical vibrations using an ESP32 microcontroller and an MPU6050 sensor.

The system measures acceleration along three axes, calculates RMS values and estimates the dominant vibration frequency using DFT. The measured values and vibration status are displayed in real time.

## Hardware and Tools Used

- ESP32 microcontroller
- MPU6050 accelerometer
- OLED display
- LEDs
- KiCad for schematic and PCB design

## Working Principle

The MPU6050 collects acceleration data, which is processed by the ESP32. Digital filtering is used to process the sensor readings, while RMS calculation and Discrete Fourier Transform are used for vibration analysis.

Based on a predefined threshold, the system classifies vibrations as normal or abnormal. The results are displayed on the OLED, and serial communication allows data logging on a PC.

## Key Features

- Three-axis acceleration measurement.
- Frequency analysis in the 0–20 Hz range.
- Digital filtering and RMS calculation.
- DFT-based dominant frequency estimation.
- Threshold-based vibration detection.
- Real-time OLED display and LED indication.
- Schematic and PCB design using KiCad.

## Learning Outcomes

This project helped me understand sensor interfacing, embedded systems, PCB design and the practical application of digital signal processing.

## Project Documentation

The project report, circuit schematic, PCB layout and prototype images will be added to this repository.
