# Fitness App Microservices

A comprehensive full-stack microservices application built with **Java Spring Boot** and **React**, designed to help users track fitness activities and receive AI-powered workout recommendations.

## 🎯 Overview

This is a modern microservices architecture demonstrating:
- **Backend**: Spring Boot microservices with MongoDB, RabbitMQ, and Spring Cloud
- **Frontend**: React with Redux, Material-UI, and OAuth2 authentication
- **Infrastructure**: Service discovery (Eureka), API Gateway, Config Server, and centralized configuration

## 🏗️ Architecture

### Backend Services

| Service | Port | Description | Tech Stack |
|---------|------|-------------|-----------|
| **Config Server** | 8888 | Centralized configuration management | Spring Cloud Config |
| **Eureka Server** | 8761 | Service discovery & registration | Netflix Eureka |
| **API Gateway** | 8080 | Request routing & OAuth2 protection | Spring Cloud Gateway |
| **User Service** | 8081 | User management & authentication | Spring Boot, MongoDB |
| **Activity Service** | 8082 | Activity tracking & management | Spring Boot, MongoDB, RabbitMQ |
| **AI Service** | 8083 | AI-powered workout recommendations | Spring Boot, React |

### Frontend
- **Port**: 5173
- **Framework**: React 19 with Vite
- **State Management**: Redux Toolkit
- **UI Library**: Material-UI (MUI)
- **Authentication**: OAuth2 with PKCE flow

## 📋 Prerequisites

- **Java 23** (for main services) / Java 17 (for Eureka)
- **Node.js 18+**
- **MongoDB** (running locally or in cloud)
- **RabbitMQ** (optional, for message queuing)
- **Maven 3.8+**

## 🚀 Quick Start

### 1. Start Backend Services (in this order)

```bash
# Terminal 1: Config Server
cd configserver
./mvnw spring-boot:run

# Terminal 2: Eureka Server
cd eureka
./mvnw spring-boot:run

# Terminal 3: API Gateway
cd gateway
./mvnw spring-boot:run

# Terminal 4: User Service
cd userservice
./mvnw spring-boot:run

# Terminal 5: Activity Service
cd activityservice
./mvnw spring-boot:run

# Terminal 6: AI Service
cd aiservice
./mvnw spring-boot:run


2. Start Frontend

cd fitness-app-frontend
npm install
npm run dev


📁 Project Structure

fitness-app-microservices/
├── configserver/           # Spring Cloud Config Server
├── eureka/                 # Netflix Eureka Service Discovery
├── gateway/                # Spring Cloud API Gateway
├── activityservice/        # Activity Management Microservice
├── aiservice/              # AI Recommendations Microservice
├── userservice/            # User Management Microservice
└── fitness-app-frontend/   # React Frontend Application


🔧 Configuration

Service Configuration Files
Located in configserver/src/main/resources/config/:
user-service.yml - User Service configuration
activity-service.yml - Activity Service configuration
ai-service.yml - AI Service configuration
api-gateway.yml - Gateway routing and OAuth2 settings

🔐 Authentication

OAuth2 Integration: Secured endpoints via Spring Security OAuth2
PKCE Flow: Enhanced security for SPA applications
Resource Server: API Gateway validates JWT tokens

💾 Database

MongoDB: Stores user data, activities, and recommendations
Collections: users, activities, ai_recommendations

📨 Message Queue

RabbitMQ: Enables asynchronous communication between services
Exchange: Fitness topic exchange for activity events

🧪 Testing

# Run tests for any service
cd [service-name]
./mvnw test

📦 Building for Production

Backend
# Build all services
cd [service-name]
./mvnw clean package -DskipTests

Frontend
npm run build
npm run preview

🔍 Service Endpoints

API Gateway (http://localhost:8080)
GET    /api/users           - Fetch all users
POST   /api/users           - Create new user
GET    /api/activities      - Fetch activities
POST   /api/activities      - Log activity
GET    /api/ai/recommend    - Get AI recommendations

Service Discovery (http://localhost:8761)
Access Eureka dashboard: http://localhost:8761
Config Server (http://localhost:8888)
GET /user-service/prod
GET /activity-service/prod
GET /ai-service/prod

🛠️ Technologies

Backend
Spring Boot 3.4.3
Spring Cloud 2024.0.0
Spring Data MongoDB
Spring Cloud Config
Netflix Eureka
Spring Cloud Gateway
Spring Security + OAuth2
Project Lombok
RabbitMQ (AMQP)

Frontend
React 19
Redux Toolkit
Material-UI (MUI)
Axios
React Router
Vite
ESLint

🤝 Contributing
Create a feature branch: git checkout -b feature/your-feature
Commit changes: git commit -am 'Add new feature'
Push to branch: git push origin feature/your-feature
Submit a pull request

📧 Contact & Support
Email: cyber.lavdixit@gmail.com