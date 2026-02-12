#  Kumbh Mela Crowd Management System

<div align="center">

![Kumbh Mela](https://img.shields.io/badge/Kumbh%20Mela-2025-orange?style=for-the-badge)
![React](https://img.shields.io/badge/React-18.2-61DAFB?style=for-the-badge&logo=react)
![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=node.js)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**A cutting-edge AI-powered crowd management system for the world's largest religious gathering**

** Now monitoring ALL 4 sacred Kumbh Mela locations: Prayagraj • Haridwar • Nashik • Ujjain**

[Features](#-features) • [Tech Stack](#-tech-stack) • [Installation](#-installation) • [Usage](#-usage) • [API](#-api-documentation)

</div>

---

##  Overview

The Kumbh Mela Crowd Management System is a comprehensive full-stack application designed to ensure safety and efficient crowd management for millions of pilgrims across **all four sacred locations** where the Kumbh Mela rotates every 12 years. Built with modern technologies including React, Node.js, AI/ML models (YOLO), and real-time WebSocket communication.

### 1. Live Crowd Heatmap 
- **Multi-location monitoring** across all 4 sacred Kumbh Mela sites
- **Real-time density visualization** using interactive maps
- Color-coded zones (Green → Yellow → Red → Critical)
- Location selector to switch between Prayagraj, Haridwar, Nashik, Ujjain
- Click on zones for detailed information
- Historical crowd data tracking
- **Technologies**: React Leaflet, OpenStreetMap

### 2. Safe Route Planner 

- AI-powered route suggestions
- Avoid crowded areas automatically
- Multiple route alternatives
- Distance, time, and safety score calculations
- Visual route display on interactive map
- **Technologies**: Leaflet.js, custom routing algorithm

### 3. Emergency Alert System 

- Real-time alert notifications
- Priority-based alert types (Critical, Warning, Info)
- Location-specific alerts
- Auto-dismiss and manual dismiss options
- Alert history tracking
- **Technologies**: Socket.io, React Toastify

### 4. Crowd Prediction & Analytics 

- AI/ML-based crowd forecasting
- 24h, 48h, and 7-day predictions
- Zone-wise predictions
- Peak hours identification
- Risk assessment charts
- Interactive visualizations
- **Technologies**: Chart.js, custom ML integration

### 5. Live Video Feed with AI Detection 

- Real-time YOLO-based people detection
- Bounding box visualization
- Accurate people counting
- Confidence score display
- Multiple camera feeds support
- **Technologies**: YOLOv8, Canvas API, WebSockets

### 6. Beautiful Dashboard 

- Real-time statistics
- Quick insights and metrics
- Recent updates feed
- Responsive design for all devices
- **Technologies**: Tailwind CSS, Framer Motion

---

##  Tech Stack

### Frontend
```
React 18.2          - UI Framework
Tailwind CSS        - Styling & Design
Framer Motion       - Animations
Leaflet.js          - Interactive Maps
Chart.js            - Data Visualization
Socket.io Client    - Real-time Updates
React Router        - Navigation
React Icons         - Icon Library
Axios               - HTTP Client
```

### Backend
```
Node.js             - Runtime Environment
Express.js          - Web Framework
Socket.io           - WebSocket Server
CORS                - Cross-Origin Support
dotenv              - Environment Variables
```

### AI/ML Integration
```
YOLOv8              - Object Detection
Python (Optional)   - ML Model Hosting
TensorFlow/PyTorch  - Deep Learning
```

---

##  Installation

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Git

### Clone the Repository

```bash
git clone https://github.com/yourusername/kumbh-mela-crowd-management.git
cd kumbh-mela-crowd-management
```

### Option 1: Install All Dependencies at Once

```bash
npm run install-all
```

### Option 2: Install Manually

#### Install Root Dependencies
```bash
npm install
```

#### Install Frontend Dependencies
```bash
cd client
npm install
cd ..
```

#### Install Backend Dependencies
```bash
cd server
npm install
cd ..
```

### Environment Setup

Create a `.env` file in the `server` directory:

```bash
cd server
cp .env.example .env
```

Edit `.env` with your configuration:
```env
PORT=5000
CLIENT_URL=http://localhost:3000
NODE_ENV=development
GOOGLE_MAPS_API_KEY=your_api_key_here
ML_MODEL_ENDPOINT=http://localhost:8000
```

---

## 🚀 Usage

### Development Mode

#### Run Both Frontend and Backend Concurrently
```bash
npm run dev
```

#### Run Frontend Only
```bash
npm run client
```

#### Run Backend Only
```bash
npm run server
```

### Access the Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000
- **Socket.io**: ws://localhost:5000

---

## 📱 Pages & Routes

| Route | Component | Description |
|-------|-----------|-------------|
| `/` | Home | Hero section + Dashboard |
| `/heatmap` | Crowd Heatmap | Live crowd density visualization |
| `/safe-route` | Safe Route Planner | AI route suggestions |
| `/prediction` | Crowd Prediction | ML-based forecasting |
| `/live-feed` | Live Video Feed | YOLO detection demo |

---

## 🔌 API Documentation

### Base URL
```
http://localhost:5000/api
```

### Endpoints

#### Crowd Management

```http
GET /api/crowd/zones
```
Get all crowd zones with current data

```http
GET /api/crowd/zones/:id
```
Get specific zone details

```http
GET /api/crowd/stats
```
Get overall crowd statistics

#### Route Planning

```http
POST /api/routes/calculate
```
Calculate safe route between two points

**Body:**
```json
{
  "start": { "lat": 25.4358, "lng": 81.8463 },
  "end": { "lat": 25.4288, "lng": 81.8403 }
}
```

```http
GET /api/routes/alternatives
```
Get alternative route suggestions

#### Alerts

```http
GET /api/alerts
```
Get all active alerts

```http
POST /api/alerts
```
Create new alert

**Body:**
```json
{
  "type": "warning",
  "title": "High Crowd Alert",
  "message": "Crowd density exceeding safe limits",
  "location": "Sangam Nose"
}
```

#### Predictions

```http
GET /api/predictions?hours=24
```
Get crowd predictions

```http
GET /api/predictions/zones/:id
```
Get zone-specific predictions

```http
GET /api/predictions/peak-hours
```
Get peak hours forecast

#### ML Detection

```http
POST /api/ml/detect
```
YOLO detection on image/video frame

```http
GET /api/ml/model-info
```
Get ML model information

```http
GET /api/ml/stats
```
Get detection statistics

---

## 🎨 Design Features

### Color Scheme (Kumbh Mela Theme)

```css
Saffron: #FF9933  /* Primary brand color */
White: #FFFFFF    /* Purity and peace */
Green: #138808    /* Spiritual growth */
```

## 🌐 Deployment

### Frontend (Vercel/Netlify)

```bash
cd client
npm run build
# Deploy dist folder
```

### Backend (Heroku/Railway/AWS)

```bash
cd server
# Set environment variables
# Deploy using your platform's CLI
```

### Environment Variables for Production

```env
NODE_ENV=production
PORT=5000
CLIENT_URL=https://your-frontend-url.com
GOOGLE_MAPS_API_KEY=your_production_key
ML_MODEL_ENDPOINT=https://your-ml-api.com
```

---


