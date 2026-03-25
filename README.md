#  Smart Warehouse Inventory Robot

Autonomous Inventory Management using Camera-Based Navigation, Path Memory & Mast Scanning

---

## 📌 Overview

Modern warehouses struggle with slow, error-prone, and unsafe manual inventory counting.  
This project presents a **low-cost autonomous robot system** that performs accurate and safe inventory scanning without interrupting operations.

The system replaces expensive LiDAR and risky drones with a **camera-based navigation approach**, combined with a **mast-mounted scanner** and **teach-and-repeat path memory**.

---

## 🎯 Problem Statement

- Manual inventory counting is **time-consuming and error-prone**
- Requires **stopping warehouse operations**
- Workers face **safety risks at height**
- No **real-time inventory visibility**
- Not scalable for **large warehouses (50,000+ SKUs)**

---

## 💡 Proposed Solution

We developed a **Smart Warehouse Inventory Robot** that:

- Navigates autonomously using **overhead cameras + ArUco markers**
- Uses a **telescopic mast scanner** to scan racks from bottom to top
- Stores paths using **Teach-and-Repeat memory** for offline operation
- Detects:
  - Missing items
  - Misplaced stock
  - Empty shelves
- Syncs data with **Warehouse Management System (WMS)**

---

##  Key Features

-  Low-cost alternative to LiDAR-based systems  
-  Safe operation (no ladders, no drones)  
-  Real-time inventory updates  
-  Offline capability using path memory  
-  Multi-level rack scanning  
-  Scalable for multiple robots  

---

##  System Architecture

The system is divided into 4 layers:

### 🔹 Application Layer
- Flask Dashboard  
- REST API  
- WMS Integration  
- JSON Data Storage  

### 🔹 Navigation Layer
- ArUco Marker Detection  
- OpenCV Tracking  
- Path Memory (Teach & Repeat)  
- Odometry  
- BFS Path Planning  

### 🔹 AI / Processing Layer
- OpenCV  
- YOLOv8  
- ZBar / ZXing  
- Image Processing  

### 🔹 Hardware Layer
- Raspberry Pi 4  
- ESP32 / Arduino  
- Camera Module  
- Ultrasonic Sensors  
- IR Sensors  
- Stepper Motor (Mast Mechanism)  

---

## ⚙️ How It Works

1. Robot is detected using **overhead camera (ArUco marker)**
2. Server sends navigation commands
3. Robot moves to rack location
4. Mast extends and scans barcodes
5. Data is processed and stored
6. Results sent to dashboard/WMS
7. Path is saved and improved over time

---

## 📊 Expected Outcomes

- 🔥 99%+ inventory accuracy  
- ⚡ 80% reduction in counting time  
- 🛡️ Improved worker safety  
- 📦 Real-time inventory visibility  

---

## 💰 Cost Advantage

-  Robot Cost: ₹20K – ₹50K  
-  System Cost: ~₹3L (multi-robot setup)  
-  Traditional Systems: ₹15L+  

### Up to **5x cheaper than existing solutions**

---

## 🌍 Sustainability Impact

- SDG 8: Decent Work & Economic Growth  
- SDG 9: Industry Innovation  
- SDG 12: Responsible Consumption  
- SDG 3: Worker Safety  

---

## 🚀 Future Scope

- AI-based route optimization (TSP)
- RFID integration
- Predictive inventory analytics
- Digital twin warehouse model
- Multi-floor navigation
- Robotic picking integration

---
