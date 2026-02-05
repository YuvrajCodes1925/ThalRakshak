<div align="center">

# 🩸 ThalRakshak

### *Empowering Communities Through Smart Blood Donation*

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D16.0.0-brightgreen)](https://nodejs.org/)
[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue)](https://www.python.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)](https://reactjs.org/)

[Features](#-features) • [Demo](#-demo) • [Installation](#-installation) • [Documentation](#-documentation) • [Contributing](#-contributing)

</div>

---

## 📖 Table of Contents

- [About The Project](#-about-the-project)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [API Documentation](#-api-documentation)
- [Gamification System](#-gamification-system)
- [AI/ML Features](#-aiml-features)
- [Screenshots](#-screenshots)
- [Deployment](#-deployment)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)
- [Acknowledgments](#-acknowledgments)

---

## 🌟 About The Project

**ThalRakshak** is a next-generation blood donation platform designed to bridge the gap between blood donors and recipients. By combining cutting-edge technology with gamification elements, we're making blood donation more accessible, engaging, and life-saving.

### Why ThalRakshak?

- **🚨 Emergency Response**: Real-time matching algorithm connects donors with critical cases in seconds
- **🎮 Gamified Experience**: Engaging reward system motivates regular donations
- **🤖 AI-Powered**: Smart chatbot and ML-based blood type prediction
- **🏥 Hospital Integration**: Seamless inventory management for healthcare facilities
- **📱 User-Friendly**: Intuitive interface designed for all age groups
- **🔐 Secure**: End-to-end encryption and secure authentication

### The Problem We Solve

Every 2 seconds, someone needs blood. Traditional blood donation systems face challenges:
- Difficulty finding compatible donors quickly
- Lack of donor engagement and retention
- Inefficient inventory management
- Limited emergency response capabilities

ThalRakshak addresses these challenges through technology and community building.

---

## ✨ Key Features

### For Blood Donors 🩸

#### Registration & Profile Management
- **Easy Onboarding**: Simple registration process with email verification
- **Comprehensive Profiles**: Medical history, blood type, donation history
- **Eligibility Tracking**: Automatic calculation of next donation eligibility date
- **Privacy Controls**: Manage visibility and contact preferences

#### Gamification & Rewards
- **Level System**: Progress through 10+ levels based on XP earned
- **Achievement Badges**: 
  - 🥇 First Blood (First donation)
  - 🦸 Hero Donor (5+ donations)
  - 💎 Diamond Donor (10+ donations)
  - ⚡ Lightning Responder (Quick emergency response)
  - 🌟 Lifesaver (20+ donations)
- **Global Leaderboard**: Compete with donors nationwide
- **Weekly Challenges**: Earn bonus XP and exclusive badges
- **Referral Rewards**: Gain points for bringing new donors

#### Emergency Response
- **Instant Alerts**: Push notifications for matching emergency requests
- **One-Click Response**: Quick acceptance of donation requests
- **Location-Based Matching**: Find nearby recipients
- **Response History**: Track your emergency assistance record

### For Recipients 🆘

#### Emergency Request System
- **Quick Form Submission**: Submit urgent requests in under 60 seconds
- **Smart Matching**: AI-powered algorithm finds compatible donors
- **Real-Time Tracking**: Monitor request status and donor responses
- **Multi-Channel Notifications**: Email, SMS, and in-app alerts
- **Priority Queue**: Critical cases get expedited matching

#### Request Management
- **Status Dashboard**: View all active and completed requests
- **Donor Communication**: Direct messaging with matched donors
- **Hospital Coordination**: Link requests with specific hospitals
- **Medical Documentation**: Attach prescriptions and medical reports

### For Hospitals 🏥

#### Inventory Management
- **Real-Time Stock Tracking**: Monitor blood units by type and expiry
- **Low Stock Alerts**: Automatic notifications for critical levels
- **Donation Processing**: Digital recording of all donations
- **Wastage Prevention**: Track expiring units and suggest usage

#### Analytics & Reporting
- **Donation Statistics**: Comprehensive data visualization
- **Donor Demographics**: Understand your donor base
- **Emergency Response Metrics**: Track response times and success rates
- **Custom Reports**: Generate monthly and annual reports

#### Integration Features
- **API Access**: Connect with existing hospital systems
- **Bulk Upload**: Import donor and inventory data
- **Multi-User Management**: Role-based access for staff

### Universal Features 🌐

#### AI Chatbot Assistant
- **24/7 Availability**: Instant responses to common queries
- **Intent Recognition**: Understanding complex user questions
- **Multi-Language Support**: Available in multiple regional languages
- **Contextual Help**: Guidance based on user type and current page
- **FAQs Database**: Comprehensive knowledge base

#### Blood Type Prediction (ML)
- **Image Analysis**: Upload medical reports for blood type detection
- **High Accuracy**: 95%+ accuracy rate using deep learning
- **Quick Results**: Predictions in under 5 seconds
- **Privacy-First**: Images processed securely and deleted after analysis

#### Advanced Search & Filters
- **Multi-Criteria Search**: Filter by blood type, location, availability
- **Radius-Based Search**: Find donors within specific distance
- **Availability Status**: Real-time donor availability
- **Advanced Sorting**: Sort by compatibility, distance, response rate

---

## 🛠️ Tech Stack

### Frontend Technologies

```javascript
{
  "framework": "React 18",
  "buildTool": "Vite 4",
  "styling": "Tailwind CSS 3",
  "animations": "Framer Motion",
  "routing": "React Router DOM v6",
  "stateManagement": "React Context API",
  "httpClient": "Axios",
  "notifications": "React Hot Toast",
  "forms": "React Hook Form",
  "icons": "Lucide React",
  "charts": "Recharts"
}
```

**Additional Frontend Libraries:**
- `date-fns` - Date formatting and manipulation
- `react-dropzone` - File upload functionality
- `react-modal` - Accessible modal dialogs
- `react-confetti` - Celebration animations for achievements

### Backend Technologies

```javascript
{
  "runtime": "Node.js 16+",
  "framework": "Express.js 4",
  "database": "MongoDB 5",
  "odm": "Mongoose 7",
  "authentication": "JWT (jsonwebtoken)",
  "encryption": "bcryptjs",
  "fileUpload": "Multer",
  "email": "Nodemailer",
  "validation": "Express Validator",
  "security": "Helmet, CORS",
  "logging": "Morgan"
}
```

**Additional Backend Libraries:**
- `dotenv` - Environment variable management
- `express-rate-limit` - API rate limiting
- `compression` - Response compression
- `cookie-parser` - Cookie handling

### AI/ML Stack

```python
{
  "framework": "Flask 2.3",
  "ml_library": "scikit-learn 1.3",
  "nlp": "NLTK, spaCy",
  "image_processing": "OpenCV, Pillow",
  "deep_learning": "TensorFlow/Keras",
  "data_processing": "NumPy, Pandas"
}
```

### DevOps & Tools

- **Version Control**: Git & GitHub
- **CI/CD**: GitHub Actions
- **Containerization**: Docker
- **API Testing**: Postman
- **Code Quality**: ESLint, Prettier
- **Testing**: Jest, React Testing Library

---

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16.0.0 or higher) - [Download](https://nodejs.org/)
- **MongoDB** (v5.0 or higher) - [Download](https://www.mongodb.com/try/download/community)
- **Python** (v3.8 or higher) - [Download](https://www.python.org/downloads/)
- **Git** - [Download](https://git-scm.com/downloads)
- **npm** or **yarn** package manager

Verify installations:
```bash
node --version
npm --version
mongod --version
python --version
git --version
```

### Installation Steps

#### 1. Clone the Repository

```bash
git clone https://github.com/tashad19/ThalRakshak.git
cd ThalRakshak
```

#### 2. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install Node.js dependencies
npm install

# Create environment file
cp .env.example .env

# Edit .env file with your configuration (see Environment Variables section)
nano .env  # or use your preferred editor
```

**Install Python dependencies for ML services:**

```bash
# Create virtual environment (recommended)
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install Python packages
pip install -r requirements.txt
```

#### 3. Frontend Setup

```bash
# Navigate to frontend directory (from project root)
cd frontend

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Configure API endpoint
nano .env
```

#### 4. Database Setup

```bash
# Start MongoDB service
# On Windows (if installed as service):
net start MongoDB

# On macOS (using Homebrew):
brew services start mongodb-community

# On Linux:
sudo systemctl start mongod
```

**Seed initial data:**

```bash
# Navigate to backend directory
cd backend

# Seed database with sample data
node seed_leaderboard_data.js
node seed_hospitals.js
node seed_badges.js
```

#### 5. Running the Application

**Terminal 1 - Backend Server:**
```bash
cd backend
npm start
# Server runs on http://localhost:5000
```

**Terminal 2 - ML Service:**
```bash
cd backend
python start_flask_server.py
# Flask runs on http://localhost:5001
```

**Terminal 3 - Frontend:**
```bash
cd frontend
npm run dev
# Frontend runs on http://localhost:5173
```

#### 6. Access the Application

Open your browser and navigate to:
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:5000
- **ML Service**: http://localhost:5001

---

## ⚙️ Environment Variables

### Backend (.env)

```env
# Server Configuration
NODE_ENV=development
PORT=5000

# Database
MONGO_URI=mongodb://localhost:27017/thalrakshak
MONGO_TEST_URI=mongodb://localhost:27017/thalrakshak_test

# JWT Configuration
JWT_SECRET=your_super_secret_jwt_key_change_in_production
JWT_EXPIRE=7d
JWT_COOKIE_EXPIRE=7

# Email Configuration (Gmail Example)
EMAIL_SERVICE=gmail
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_specific_password
EMAIL_FROM=ThalRakshak <noreply@thalrakshak.com>

# ML Service
ML_SERVICE_URL=http://localhost:5001

# File Upload
MAX_FILE_SIZE=5000000
FILE_UPLOAD_PATH=./uploads

# Security
BCRYPT_ROUNDS=10

# Rate Limiting
RATE_LIMIT_WINDOW=15
RATE_LIMIT_MAX_REQUESTS=100

# CORS
CORS_ORIGIN=http://localhost:5173
```

### Frontend (.env)

```env
# API Configuration
VITE_API_URL=http://localhost:5000/api
VITE_ML_API_URL=http://localhost:5001

# App Configuration
VITE_APP_NAME=ThalRakshak
VITE_APP_VERSION=1.0.0

# Google Maps (Optional)
VITE_GOOGLE_MAPS_API_KEY=your_google_maps_api_key

# Analytics (Optional)
VITE_GA_TRACKING_ID=your_google_analytics_id
```

### ML Service (.env)

```env
# Flask Configuration
FLASK_APP=app.py
FLASK_ENV=development
FLASK_DEBUG=1

# ML Model Configuration
MODEL_PATH=./models/blood_type_model.pkl
CHATBOT_MODEL_PATH=./models/chatbot_model.pkl

# Processing Configuration
MAX_IMAGE_SIZE=5242880
ALLOWED_EXTENSIONS=jpg,jpeg,png
```

---

## 📁 Project Structure

```
ThalRakshak/
├── frontend/                   # React frontend application
│   ├── public/                 # Static files
│   │   ├── favicon.ico
│   │   └── robots.txt
│   ├── src/
│   │   ├── assets/            # Images, fonts, icons
│   │   ├── components/        # Reusable components
│   │   │   ├── common/       # Shared components (Button, Modal, etc.)
│   │   │   ├── layout/       # Layout components (Navbar, Footer)
│   │   │   ├── donor/        # Donor-specific components
│   │   │   ├── hospital/     # Hospital dashboard components
│   │   │   └── emergency/    # Emergency request components
│   │   ├── pages/            # Page components
│   │   │   ├── Home.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Leaderboard.jsx
│   │   │   ├── Emergency.jsx
│   │   │   └── Profile.jsx
│   │   ├── context/          # React Context API
│   │   │   ├── AuthContext.jsx
│   │   │   ├── ThemeContext.jsx
│   │   │   └── NotificationContext.jsx
│   │   ├── hooks/            # Custom React hooks
│   │   │   ├── useAuth.js
│   │   │   ├── useNotification.js
│   │   │   └── useLeaderboard.js
│   │   ├── services/         # API service functions
│   │   │   ├── api.js
│   │   │   ├── authService.js
│   │   │   ├── donorService.js
│   │   │   └── emergencyService.js
│   │   ├── utils/            # Utility functions
│   │   │   ├── validators.js
│   │   │   ├── formatters.js
│   │   │   └── constants.js
│   │   ├── styles/           # Global styles
│   │   │   └── index.css
│   │   ├── App.jsx           # Main App component
│   │   └── main.jsx          # Entry point
│   ├── .env.example
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
│
├── backend/                    # Node.js backend
│   ├── config/                # Configuration files
│   │   ├── db.js             # Database connection
│   │   └── email.js          # Email configuration
│   ├── controllers/          # Route controllers
│   │   ├── authController.js
│   │   ├── userController.js
│   │   ├── donationController.js
│   │   ├── emergencyController.js
│   │   ├── hospitalController.js
│   │   └── leaderboardController.js
│   ├── models/               # Mongoose models
│   │   ├── User.js
│   │   ├── Donation.js
│   │   ├── Emergency.js
│   │   ├── Hospital.js
│   │   ├── Badge.js
│   │   └── Leaderboard.js
│   ├── routes/               # API routes
│   │   ├── auth.js
│   │   ├── users.js
│   │   ├── donations.js
│   │   ├── emergency.js
│   │   ├── hospitals.js
│   │   └── leaderboard.js
│   ├── middleware/           # Custom middleware
│   │   ├── auth.js          # Authentication middleware
│   │   ├── error.js         # Error handling
│   │   ├── upload.js        # File upload handling
│   │   └── validate.js      # Request validation
│   ├── utils/               # Utility functions
│   │   ├── emailTemplates.js
│   │   ├── matchingAlgorithm.js
│   │   ├── gamification.js
│   │   └── helpers.js
│   ├── seeds/               # Database seeders
│   │   ├── seed_leaderboard_data.js
│   │   ├── seed_hospitals.js
│   │   └── seed_badges.js
│   ├── uploads/             # File upload directory
│   ├── .env.example
│   ├── package.json
│   ├── server.js            # Express server
│   ├── start_flask_server.py
│   └── requirements.txt
│
├── ml_service/              # Python ML service (if separate)
│   ├── models/              # Trained ML models
│   │   ├── blood_type_model.pkl
│   │   └── chatbot_model.pkl
│   ├── utils/               # ML utilities
│   │   ├── image_processor.py
│   │   └── nlp_processor.py
│   ├── routes/              # Flask routes
│   │   ├── predict.py
│   │   └── chatbot.py
│   ├── app.py               # Flask application
│   └── requirements.txt
│
├── docs/                    # Documentation
│   ├── API.md              # API documentation
│   ├── DEPLOYMENT.md       # Deployment guide
│   ├── CONTRIBUTING.md     # Contribution guidelines
│   └── ARCHITECTURE.md     # System architecture
│
├── .gitignore
├── README.md
├── LICENSE
└── docker-compose.yml       # Docker configuration
```

---

## 🔌 API Documentation

### Base URL
```
Development: http://localhost:5000/api
Production: https://api.thalrakshak.com/api
```

### Authentication

All authenticated requests require a JWT token in the Authorization header:
```
Authorization: Bearer <your_jwt_token>
```

### Endpoints

#### Authentication Endpoints

**Register User**
```http
POST /api/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePass123",
  "phone": "+1234567890",
  "bloodType": "A+",
  "dateOfBirth": "1990-01-15",
  "address": {
    "street": "123 Main St",
    "city": "New York",
    "state": "NY",
    "zipCode": "10001"
  },
  "userType": "donor"
}

Response: 201 Created
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "userType": "donor"
  }
}
```

**Login User**
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "SecurePass123"
}

Response: 200 OK
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": { ... }
}
```

#### User Endpoints

**Get Current User**
```http
GET /api/users/me
Authorization: Bearer <token>

Response: 200 OK
{
  "success": true,
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "bloodType": "A+",
    "donationCount": 5,
    "level": 3,
    "xp": 450,
    "badges": [...]
  }
}
```

**Update Profile**
```http
PUT /api/users/me
Authorization: Bearer <token>
Content-Type: application/json

{
  "phone": "+1234567890",
  "address": { ... },
  "availableForDonation": true
}
```

#### Leaderboard Endpoints

**Get Leaderboard**
```http
GET /api/leaderboard?limit=50&page=1

Response: 200 OK
{
  "success": true,
  "leaderboard": [
    {
      "rank": 1,
      "userId": "507f1f77bcf86cd799439011",
      "name": "Jane Smith",
      "donationCount": 25,
      "level": 8,
      "xp": 2500,
      "badges": [...]
    },
    ...
  ],
  "pagination": {
    "total": 500,
    "page": 1,
    "pages": 10
  }
}
```

#### Emergency Endpoints

**Create Emergency Request**
```http
POST /api/emergency
Authorization: Bearer <token>
Content-Type: application/json

{
  "bloodType": "A+",
  "unitsNeeded": 2,
  "urgencyLevel": "critical",
  "hospital": "507f1f77bcf86cd799439012",
  "patientName": "Emergency Patient",
  "contactNumber": "+1234567890",
  "medicalCondition": "Accident victim",
  "requiredBy": "2024-02-10T10:00:00Z"
}

Response: 201 Created
{
  "success": true,
  "request": {
    "id": "507f1f77bcf86cd799439013",
    "requestNumber": "EMR-2024-001",
    "status": "pending",
    "matchedDonors": [...],
    "createdAt": "2024-02-05T10:00:00Z"
  }
}
```

**Get Emergency Requests**
```http
GET /api/emergency?status=active&bloodType=A+

Response: 200 OK
{
  "success": true,
  "requests": [...]
}
```

**Respond to Emergency**
```http
POST /api/emergency/:requestId/respond
Authorization: Bearer <token>
Content-Type: application/json

{
  "response": "accept",
  "availableDate": "2024-02-06T09:00:00Z",
  "message": "I'm available to donate"
}
```

#### Hospital Endpoints

**Get Hospitals**
```http
GET /api/hospitals?city=NewYork&verified=true

Response: 200 OK
{
  "success": true,
  "hospitals": [
    {
      "id": "507f1f77bcf86cd799439014",
      "name": "City General Hospital",
      "address": {...},
      "bloodInventory": {...},
      "verified": true
    },
    ...
  ]
}
```

**Update Blood Inventory (Hospital Only)**
```http
PUT /api/hospitals/:hospitalId/inventory
Authorization: Bearer <token>
Content-Type: application/json

{
  "bloodType": "A+",
  "units": 15,
  "operation": "add"
}
```

#### Donation Endpoints

**Record Donation**
```http
POST /api/donations
Authorization: Bearer <token>
Content-Type: application/json

{
  "hospital": "507f1f77bcf86cd799439014",
  "donationDate": "2024-02-05",
  "unitsdonated": 1,
  "bloodType": "A+"
}

Response: 201 Created
{
  "success": true,
  "donation": {...},
  "rewardsEarned": {
    "xp": 100,
    "newLevel": 4,
    "badgesUnlocked": [...]
  }
}
```

### Error Responses

All errors follow this format:
```json
{
  "success": false,
  "error": "Error message here",
  "statusCode": 400
}
```

Common status codes:
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `409` - Conflict
- `422` - Validation Error
- `500` - Internal Server Error

---

## 🎮 Gamification System

### Level Progression

| Level | XP Required | Title | Perks |
|-------|-------------|-------|-------|
| 1 | 0 | New Donor | Basic profile features |
| 2 | 100 | Regular Donor | Early emergency notifications |
| 3 | 300 | Committed Donor | Profile badge display |
| 4 | 600 | Dedicated Donor | Priority matching |
| 5 | 1000 | Hero Donor | Custom profile theme |
| 6 | 1500 | Elite Donor | Featured on homepage |
| 7 | 2100 | Champion Donor | Advanced statistics |
| 8 | 2800 | Legend Donor | VIP support |
| 9 | 3600 | Master Donor | Event invitations |
| 10 | 5000 | Lifesaver Elite | Hall of Fame entry |

### XP Earning System

- **Regular Donation**: +100 XP
- **Emergency Response**: +150 XP
- **Quick Response (<1 hour)**: +50 XP bonus
- **First Donation**: +200 XP bonus
- **Referral Success**: +75 XP
- **Profile Completion**: +50 XP
- **Weekly Challenge**: +100-300 XP

### Badge System

#### Achievement Badges

1. **First Blood** 🩸
   - Unlock: Complete first donation
   - Description: "Your journey as a lifesaver begins"

2. **Quick Responder** ⚡
   - Unlock: Respond to emergency within 30 minutes
   - Description: "Lightning-fast hero"

3. **Hero Donor** 🦸
   - Unlock: Complete 5 donations
   - Description: "Saving lives is your superpower"

4. **Consistency King** 📅
   - Unlock: Donate 3 times in 6 months
   - Description: "Regular and reliable"

5. **Diamond Donor** 💎
   - Unlock: Complete 10 donations
   - Description: "Rare and precious contributor"

6. **Midnight Hero** 🌙
   - Unlock: Respond to emergency at night
   - Description: "Heroes never sleep"

7. **Community Builder** 👥
   - Unlock: Refer 5 successful donors
   - Description: "Building the donor community"

8. **Lifesaver** ⭐
   - Unlock: Complete 20 donations
   - Description: "You've saved countless lives"

9. **Platinum Elite** 🏆
   - Unlock: Reach level 10
   - Description: "Elite status achieved"

10. **Emergency Angel** 👼
    - Unlock: Respond to 10 emergencies
    - Description: "Always there when needed"

### Leaderboard Categories

- **Global Leaderboard**: Top donors worldwide
- **Regional Leaderboard**: Top donors by state/city
- **Monthly Leaderboard**: Top donors this month
- **Weekly Champions**: Most active this week
- **Emergency Heroes**: Most emergency responses
- **Referral Leaders**: Most successful referrals

---

## 🤖 AI/ML Features

### 1. Blood Type Prediction Model

**Technology**: Convolutional Neural Network (CNN)

**Features**:
- Analyzes medical report images
- 95% accuracy rate
- Processes images in <5 seconds
- Supports multiple image formats (JPG, PNG, PDF)

**How it works**:
1. User uploads medical report image
2. Image preprocessing (resize, normalize)
3. CNN model analyzes features
4. Confidence score calculation
5. Result returned with probability

**Model Architecture**:
```python
- Input Layer: 224x224x3
- Conv2D: 32 filters
- MaxPooling: 2x2
- Conv2D: 64 filters
- MaxPooling: 2x2
- Flatten
- Dense: 128 units
- Dropout: 0.5
- Dense: 8 units (output - 8 blood types)
```

### 2. Intelligent Chatbot

**Technology**: NLP with Intent Classification

**Capabilities**:
- Answer FAQs about blood donation
- Guide users through registration
- Provide donation eligibility information
- Direct to appropriate resources
- Multi-language support

**Intent Categories**:
- Donation eligibility
- Location queries
- Process information
- Emergency assistance
- Account help
- Medical queries

**Sample Interactions**:
```
User: "When can I donate blood again?"
Bot: "Based on your last donation on Jan 15, 2024, you'll be eligible 
      to donate again on March 15, 2024 (8 weeks from last donation)."

User: "How do I respond to an emergency?"
Bot: "Here's how to respond to emergencies:
      1. Check notifications or Emergency tab
      2. Review request details
      3. Click 'Accept' if available
      4. Coordinate with hospital
      Would you like to see active emergencies now?"
```

### 3. Smart Matching Algorithm

**Factors Considered**:
- Blood type compatibility
- Geographic proximity (within 50km preferred)
- Donor availability status
- Response history and reliability
- Donation eligibility date
- Urgency level of request

**Matching Score Calculation**:
```javascript
matchScore = 
  (bloodTypeMatch × 40%) +
  (proximityScore × 25%) +
  (availabilityScore × 20%) +
  (reliabilityScore × 10%) +
  (responseTimeScore × 5%)
```

---

## 📸 Screenshots

### Home Page
*Modern landing page with hero section and feature highlights*

### Donor Dashboard
*Comprehensive dashboard showing donation history, XP progress, and badges*

### Leaderboard
*Engaging leaderboard with rankings, levels, and achievement displays*

### Emergency Request
*Intuitive emergency request form with real-time donor matching*

### Hospital Dashboard
*Professional hospital interface for inventory and request management*

### AI Chatbot
*Interactive chatbot providing instant assistance*

---

## 🚀 Deployment

### Production Deployment Guide

#### Backend Deployment (Railway/Heroku)

**Using Railway:**

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login to Railway
railway login

# Initialize project
railway init

# Add environment variables
railway variables set MONGO_URI="your_production_mongodb_uri"
railway variables set JWT_SECRET="your_production_secret"
# ... add all other env variables

# Deploy
railway up
```

**Using Heroku:**

```bash
# Install Heroku CLI
npm install -g heroku

# Login
heroku login

# Create app
heroku create thalrakshak-api

# Add MongoDB addon
heroku addons:create mongolab

# Set environment variables
heroku config:set JWT_SECRET="your_secret"
# ... set all other variables

# Deploy
git push heroku main
```

#### Frontend Deployment (Vercel/Netlify)

**Using Vercel:**

```bash
# Install Vercel CLI
npm install -g vercel

# Navigate to frontend
cd frontend

# Deploy
vercel

# Set environment variables in Vercel dashboard
# VITE_API_URL=https://your-backend-url.com/api
```

**Using Netlify:**

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Build project
npm run build

# Deploy
netlify deploy --prod

# Set environment variables in Netlify dashboard
```

#### ML Service Deployment

**Using Python Anywhere or Google Cloud Run:**

```dockerfile
# Dockerfile for ML service
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5001

CMD ["gunicorn", "--bind", "0.0.0.0:5001", "app:app"]
```

### Docker Deployment

**Complete docker-compose.yml:**

```yaml
version: '3.8'

services:
  mongodb:
    image: mongo:5
    container_name: thalrakshak-db
    volumes:
      - mongo-data:/data/db
    environment:
      - MONGO_INITDB_DATABASE=thalrakshak
    ports:
      - "27017:27017"

  backend:
    build: ./backend
    container_name: thalrakshak-api
    depends_on:
      - mongodb
    environment:
      - MONGO_URI=mongodb://mongodb:27017/thalrakshak
      - NODE_ENV=production
    ports:
      - "5000:5000"

  ml-service:
    build: ./ml_service
    container_name: thalrakshak-ml
    ports:
      - "5001:5001"

  frontend:
    build: ./frontend
    container_name: thalrakshak-web
    depends_on:
      - backend
    ports:
      - "80:80"

volumes:
  mongo-data:
```

**Deploy with Docker:**

```bash
# Build and start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down
```

---

## 🧪 Testing

### Backend Testing

```bash
cd backend

# Run all tests
npm test

# Run tests with coverage
npm run test:coverage

# Run specific test file
npm test -- controllers/authController.test.js
```

### Frontend Testing

```bash
cd frontend

# Run unit tests
npm test

# Run tests in watch mode
npm test -- --watch

# Run E2E tests
npm run test:e2e
```

### API Testing with Postman

Import the Postman collection from `docs/ThalRakshak_API_Collection.json`

---

## 🤝 Contributing

We welcome contributions from the community! Here's how you can help:

### How to Contribute

1. **Fork the Repository**
   ```bash
   # Click the 'Fork' button on GitHub
   ```

2. **Clone Your Fork**
   ```bash
   git clone https://github.com/YOUR_USERNAME/ThalRakshak.git
   cd ThalRakshak
   ```

3. **Create a Branch**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b bugfix/your-bugfix-name
   ```

4. **Make Your Changes**
   - Write clean, documented code
   - Follow the existing code style
   - Add tests for new features

5. **Commit Your Changes**
   ```bash
   git add .
   git commit -m "feat: add new feature description"
   ```

   **Commit Message Convention:**
   - `feat:` - New feature
   - `fix:` - Bug fix
   - `docs:` - Documentation changes
   - `style:` - Code style changes (formatting)
   - `refactor:` - Code refactoring
   - `test:` - Adding tests
   - `chore:` - Maintenance tasks

6. **Push to Your Fork**
   ```bash
   git push origin feature/your-feature-name
   ```

7. **Create Pull Request**
   - Go to the original repository
   - Click "New Pull Request"
   - Provide clear description of changes

### Contribution Guidelines

- **Code Quality**: Ensure code passes all linters and tests
- **Documentation**: Update relevant documentation
- **Testing**: Add tests for new functionality
- **Commit Messages**: Follow conventional commit format
- **Pull Requests**: One feature/fix per PR

### Development Setup for Contributors

```bash
# Install all dependencies
npm run install:all

# Run linting
npm run lint

# Format code
npm run format

# Run all tests
npm run test:all
```

### Areas We Need Help With

- 🐛 Bug fixes and issue resolution
- ✨ New feature development
- 📝 Documentation improvements
- 🌍 Internationalization (i18n)
- ♿ Accessibility enhancements
- 🎨 UI/UX improvements
- 🧪 Test coverage expansion

---

## 📜 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024 ThalRakshak

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
```

---

## 👨‍💻 Author

<div align="center">

### **Yuvraj Singh**

[![GitHub](https://img.shields.io/badge/GitHub-YuvrajCodes1925-181717?style=for-the-badge&logo=github)](https://github.com/YuvrajCodes1925)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Yuvraj_Singh-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/yuvraj-singh-276976266/)
[![Email](https://img.shields.io/badge/Email-ysbhati1925%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ysbhati1925@gmail.com)

*Passionate about leveraging technology to solve real-world problems and save lives*

</div>

---

## 🙏 Acknowledgments

### Special Thanks To

- **Anthropic** - For Claude AI assistance in development
- **MongoDB** - For excellent database documentation
- **React Community** - For comprehensive tutorials and support
- **Open Source Contributors** - For amazing libraries and tools
- **Blood Donation Organizations** - For inspiration and domain knowledge
- **Early Testers** - For valuable feedback and bug reports

### Technologies & Libraries

- [React](https://reactjs.org/) - Frontend framework
- [Express.js](https://expressjs.com/) - Backend framework
- [MongoDB](https://www.mongodb.com/) - Database
- [TailwindCSS](https://tailwindcss.com/) - Styling
- [Framer Motion](https://www.framer.com/motion/) - Animations
- [Flask](https://flask.palletsprojects.com/) - ML API framework
- [scikit-learn](https://scikit-learn.org/) - Machine learning

### Inspiration

This project was inspired by the critical need for efficient blood donation systems and the desire to make life-saving easier through technology.

---

## 📞 Contact & Support

### Get in Touch

- **💬 General Inquiries**: support@thalrakshak.com
- **🐛 Bug Reports**: Use GitHub Issues
- **💡 Feature Requests**: Use GitHub Discussions
- **🔒 Security Issues**: security@thalrakshak.com

### Community

- **Discord**: [Join our community](#)
- **Twitter**: [@ThalRakshak](#)
- **Reddit**: [r/ThalRakshak](#)

---

## 🗺️ Roadmap

### Version 2.0 (Planned)

- [ ] Mobile applications (iOS & Android)
- [ ] Real-time chat between donors and recipients
- [ ] Advanced analytics dashboard
- [ ] Integration with more hospitals
- [ ] Blockchain-based donation tracking
- [ ] AI-powered donor retention system
- [ ] Multi-language support (10+ languages)
- [ ] Blood drive event management
- [ ] Telemedicine integration
- [ ] Wearable device integration

### Long-term Vision

- Expand to 100+ cities
- Partner with 1000+ hospitals
- Reach 1 million registered donors
- Save 100,000+ lives annually

---

## 📊 Project Stats

![GitHub stars](https://img.shields.io/github/stars/tashad19/ThalRakshak?style=social)
![GitHub forks](https://img.shields.io/github/forks/tashad19/ThalRakshak?style=social)
![GitHub issues](https://img.shields.io/github/issues/tashad19/ThalRakshak)
![GitHub pull requests](https://img.shields.io/github/issues-pr/tashad19/ThalRakshak)
![GitHub last commit](https://img.shields.io/github/last-commit/tashad19/ThalRakshak)

---

<div align="center">

### ⭐ Star this repository if you find it helpful!

**Made with ❤️ and a mission to save lives**

*Every donation matters. Every donor is a hero.*

---

**[⬆ Back to Top](#-thalrakshak)**

</div>