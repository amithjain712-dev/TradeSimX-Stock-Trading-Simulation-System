<h1 align="center">💹 TradeSimX — Stock Trading Simulation System 💻</h1>

<p align="center">
  <i>A Java-based terminal application simulating real-world stock trading — trade, analyze, and master market strategies without financial risk.</i>
</p>

---

## 📘 Software Requirements Specification (SRS)

### 🧭 Table of Contents
1. [Introduction](#1-introduction)  
2. [Overall Description](#2-overall-description)  
3. [System Features](#3-system-features)  
4. [Non-functional Requirements](#4-non-functional-requirements)  
5. [External Interface Requirements](#5-external-interface-requirements)  
6. [Other Requirements](#6-other-requirements)  
7. [Appendices](#7-appendices)

---

## 1. Introduction

### 1.1 Purpose
This document defines the **functional and non-functional requirements** for the development of the **Stock Trading Simulation System (TradeSimX)**.  
It provides a safe, interactive environment to simulate trading activities — **buy/sell**, **short selling**, **margin trading**, and **technical analysis** — without any financial risk.

### 1.2 Scope
TradeSimX replicates the behavior of a live trading platform by offering:
- Real-time simulated stock price fluctuations  
- Portfolio and fund management  
- Technical indicators (SMA, EMA)  
- Order matching engine using priority queues  
- Analytics for top-performing stocks  

### 1.3 Definitions & Acronyms
| Term | Definition |
|------|-------------|
| SMA | Simple Moving Average |
| EMA | Exponential Moving Average |
| UI | User Interface |
| API | Application Programming Interface |

### 1.4 References
- Java SE Documentation  
- Standard DSA resources on priority queues

### 1.5 Overview
This SRS outlines the complete system design, including functionality, structure, and operating environment for implementation.

---

## 2. Overall Description

### 2.1 Product Perspective
TradeSimX functions as a **standalone terminal-based simulator**, providing command-line access for trading operations, portfolio tracking, and analytics.

### 2.2 Product Features
- 🔐 **User Authentication:** Secure login and registration  
- 💼 **Portfolio Management:** Track holdings and asset values  
- 💸 **Trading Operations:** Buy/Sell, Margin, and Short Selling  
- ⚙️ **Order Matching:** Priority-queue-based engine  
- 📊 **Market Simulation:** Real-time price updates  
- 🧮 **Technical Indicators:** SMA and EMA calculation  
- 📰 **Market Analytics:** Top/worst stock performers  
- 💰 **Funds Management:** Add and manage account balance  

### 2.3 User Classes
- **Beginners:** Learn trading mechanics safely  
- **Experienced Users:** Test strategies with simulated market data  

### 2.4 Operating Environment
- Platform: Java-supported OS (Windows, macOS, Linux)  
- Interface: Command-line terminal  

### 2.5 Design & Implementation Constraints
- Developed entirely in **Java**  
- Data is **simulated**, not fetched from real APIs  
- Efficient **priority queue** implementation required  

### 2.6 Assumptions & Dependencies
- Java pre-installed  
- Simulated market data and prices  

---

## 3. System Features

### 3.1 🔑 User Registration & Authentication
- **Input:** Username, Password  
- **Process:** Validate and store credentials securely  
- **Output:** Successful login/registration message  

### 3.2 💼 Portfolio Management
- **Input:** Stock symbol, quantity  
- **Output:** Holdings summary with portfolio valuation  

### 3.3 💸 Trading Operations
- **Input:** Stock symbol, quantity, order type  
- **Output:** Confirmation and portfolio update  

### 3.4 ⚙️ Limit Orders & Order Matching
- **Description:** Matches buy/sell orders via priority queues  
- **Input:** Stock symbol, price, quantity  
- **Output:** Order status and execution details  

### 3.5 🕒 Market Simulation
- **Description:** Dynamic price updates every 5 seconds  
- **Output:** Live stock price feed  

### 3.6 📰 Market News & Analytics
- **Output:** Trending news, top/worst performers  

### 3.7 📈 Technical Indicators (SMA, EMA)
- **Input:** Stock symbol, time period  
- **Output:** Computed indicator values  

### 3.8 🧾 Transaction History & Funds Management
- **Input:** Amount, transaction request  
- **Output:** Transaction log and updated account balance  

---

## 4. Non-functional Requirements

### 4.1 ⚡ Performance
- Efficient order matching for up to **10,000 concurrent trades**  
- Real-time updates every **5 seconds**

### 4.2 🔐 Security
- Passwords hashed before storage  
- User data isolated per session  

### 4.3 🧭 Usability
- Clear and minimal terminal interface  
- Helpful prompts and error messages  

### 4.4 🧱 Reliability
- Accurate transaction handling  
- Stable simulation runtime  

### 4.5 🔧 Maintainability
- Modular, documented Java classes  
- Easy future integration with APIs or GUI  

---

## 5. External Interface Requirements
No external API integrations in this version.  
All market behavior is internally simulated within the system.

---

## 6. Other Requirements
Future versions may include:
- Integration with live financial data APIs  
- GUI-based dashboard for real-time monitoring  
- Advanced strategy backtesting  

---

## 7. Appendices
- Source language: **Java (JDK 17+)**  
- IDE: IntelliJ IDEA / VS Code  
- Dependencies: None (core Java libraries only)

---

<h3 align="center">🧠 “Trade smart. Learn faster. Risk nothing.”</h3>
