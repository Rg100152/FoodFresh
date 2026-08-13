# 🥗 FoodFresh — Smart Food Freshness Checker

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/Rg100152/FoodFresh)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**FoodFresh** is an intelligent, full-stack web application that helps users check the freshness of food items and track expiry dates. Using AI-powered image recognition and barcode scanning, it provides instant freshness scores, shelf life estimates, and smart pantry management.

![FoodFresh Dashboard Preview](https://via.placeholder.com/800x400/2e7d32/ffffff?text=FoodFresh+Smart+Food+Freshness+Checker)

## ✨ Key Features

### 🍎 AI-Powered Freshness Detection
- **Image Recognition**: Capture photos of fruits, vegetables, or packaged food
- **Freshness Score**: Get an instant percentage score (e.g., 92% Fresh)
- **Quality Status**: Clear labels - Fresh, Medium, or Rotten
- **Shelf Life**: Know how long the item can be stored

### 📱 Smart Scanning
- **Camera Integration**: Live photo capture within the app
- **Barcode Scanner**: Scan product barcodes for instant expiry info
- **OCR Ready**: Future support for text-based expiry date reading

### 🏠 Smart Pantry Management
- **Pantry Inventory**: Maintain a digital list of all food items
- **Expiry Tracking**: Monitor expiry dates for all items
- **Filter & Search**: Quickly find items by status or category
- **Quick Add**: Manually add items or save from scan results

### 🔔 Smart Alerts
- **Push Notifications**: Get alerts 1-2 days before items expire
- **Status Overview**: Dashboard shows fresh, expiring, and rotten counts
- **Visual Indicators**: Color-coded status badges for quick scanning

## 🏗️ System Architecture

```mermaid
graph TB
    A[Mobile/Web Client] -->|HTTPS| B[Backend API]
    B --> C[AI Model - CNN/YOLO]
    B --> D[Database - MongoDB]
    B --> E[Cloud Storage - Firebase/AWS]
    C -->|Freshness Score| B
    D -->|User/Pantry Data| B
    E -->|Images| B
    B -->|JSON Response| A
