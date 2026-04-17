# 🌍 Smart Carbon Tracker

## 📌 Overview
Smart Carbon Tracker is a simple web-based application that helps users calculate and visualize their daily carbon footprint.

It takes input like:
- 🚗 Travel distance (km/day)
- 💡 Electricity usage (kWh/day)
- 🍽️ Meals per day

And provides:
- Total CO₂ emission per day
- Monthly carbon tracking
- Graphical representation
- Smart eco-friendly suggestions

---

## 🏗️ Architecture / Design

This project follows a **Frontend-only Architecture** (Client-side Web App).

### 🔹 1. Frontend Layer
Built using:
- HTML → Structure
- CSS → Styling (Dark/Light Theme)
- JavaScript → Logic & Functionality

---

### 🔹 2. Functional Modules

#### 📥 Input Module
- Takes user input:
  - Travel (km)
  - Electricity (kWh)
  - Meals

#### ⚙️ Calculation Module
Carbon formula:Total CO₂ = (km × 0.21) + (electricity × factor) + (meals × 2.5

- Transport factor = 0.21  
- Food factor = 2.5  
- Electricity factor:
  - India → 0.7  
  - Other countries → 0.4  

---

#### 🌐 Location Detection Module
- API Used: https://ipapi.co/json/
- Detects user's country
- Adjusts electricity emission factor

---

#### 📊 Visualization Module
- Uses **Chart.js**
- Displays a doughnut chart:
  - Transport CO₂
  - Electricity CO₂
  - Food CO₂

---

#### 💾 Storage Module
- Uses **localStorage**
- Stores daily carbon values
- Calculates monthly total

---

#### 💡 Suggestion Module
Provides tips based on highest emission:
- Transport → Use public transport 🚗
- Electricity → Save energy 💡
- Food → Try plant-based diet 🥗

---

## 🔄 Workflow
1. User enters daily data  
2. App fetches location using API  
3. Carbon footprint is calculated  
4. Results displayed (CO₂, chart, progress bar)  
5. Data stored in localStorage  
6. Monthly total updated  
7. Suggestions shown  

---

## ⚙️ Features
- 🌙 Dark/Light Mode Toggle  
- ⚡ Real-time Calculation  
- 📊 Monthly Tracking  
- 📉 Doughnut Chart Visualization  
- 🌱 Smart Eco Suggestions  

---

## 🚧 Challenges Faced
- Handling asynchronous API calls  
- Updating chart dynamically  
- Managing localStorage data  
- Creating responsive UI  

---

## 🚀 Future Improvements
- User login system  
- Cloud database integration  
- Weekly/Yearly reports  
- More accurate emission factors  
- Mobile app version  

---

## 👨‍💻 Tech Stack
- HTML  
- CSS  
- JavaScript  
- Chart.js  
- IP Geolocation API  

---

## 📷 Output Preview
(Add screenshots here after uploading your project)

---

## 📎 How to Run
1. Download or clone the repository  
2. Open `index.html` in browser  
3. Enter your daily data  
4. Click **Calculate**  

---

## 📌 Conclusion
This project helps users become aware of their carbon footprint and encourages eco-friendly habits through simple tracking and visualization.
