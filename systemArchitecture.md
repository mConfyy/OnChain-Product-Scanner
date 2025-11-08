#  OnSkin System Architecture

### Overview
**OnSkin** is an AI-powered product scanner that helps users understand the ingredients in skincare and cosmetic products.  
This document provides a technical overview of the system’s architecture — covering the **frontend**, **backend**, and **database stack**, how components communicate, and why the overall approach is **technically feasible and scalable**.

# System Architecture Diagram
![Onskin System Architecture Diagram](./OnSkin-SystemArchitecture.png)


The architecture follows a **client–server model** with a modular, cloud-based backend that supports scalability, rapid API integration, and machine learning processing.

# Frontend Stack: 

- **Technology:** Flutter (for cross-platform Android & iOS)  
- **Languages:** Dart, HTML/CSS (for web wrapper)  
- **Purpose:** Deliver a smooth, native-like experience for scanning and ingredient lookup.  

### Core Components:
1. **Camera Scanner Module** – Captures barcode or product label images for analysis.  
2. **Ingredient Viewer** – Displays breakdowns and safety ratings.  
3. **AI Skin Helper Chat** – Provides real-time personalized recommendations.  
4. **User Profile & History** – Stores previous scans and preferences.  

# Backend Stack:

- **Framework:** Node.js (Express.js)  
- **Programming Language:** JavaScript / TypeScript  
- **Hosting:** Google Cloud Run or AWS Lambda (for serverless scalability)  
- **Authentication:** Firebase Authentication (Google, Facebook, Apple, Email)  
- **AI Engine:** TensorFlow Lite + Custom-trained models for:
  - Ingredient recognition
  - Counterfeit detection via image comparison
  - Product recommendation scoring

# Database Stack:
- **Primary Database:** Firebase Firestore (NoSQL)  
- **Backup/Analytics:** PostgreSQL (for reporting and analytics)  
- **Storage:** Google Cloud Storage for product and packaging images.  

# How Each Component Communicates With Each Other: 
1. The user scans a product via the **mobile app**.  
2. The image is sent securely to the **backend API**.  
3. The backend routes the request to:
   
   -The **AI analysis service** (for ingredient or counterfeit detection)
   
   -The **database** (for product and ingredient lookup)
4. Results are sent back to the mobile client via **JSON response**.  
5. The client displays the ingredient report, risk ratings, and recommendations.

# Why This Architecture Works:

1. **Scalability:**  
   Using Firebase + serverless backend allows easy scaling with user growth.

2. **Cross-Platform Reach:**  
   Flutter ensures consistent experience on Android and iOS with a single codebase.

3. **Performance & Cost Efficiency:**  
   Serverless APIs and lightweight AI models reduce hosting costs and latency.

