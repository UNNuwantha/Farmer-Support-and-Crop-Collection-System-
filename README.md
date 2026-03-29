# 🌾 Farmer Support and Crop Collection System

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js Version](https://img.shields.io/badge/Node.js-18.x-green.svg)](https://nodejs.org/)
[![React Version](https://img.shields.io/badge/React-18.x-blue.svg)](https://reactjs.org/)
[![React Native Version](https://img.shields.io/badge/React%20Native-0.72.x-61DAFB.svg)](https://reactnative.dev/)
[![MySQL Version](https://img.shields.io/badge/MySQL-8.0-4479A1.svg)](https://www.mysql.com/)
[![Express.js](https://img.shields.io/badge/Express.js-4.x-000000.svg)](https://expressjs.com/)

## 📋 Overview

The **Farmer Support and Crop Collection System** is a comprehensive cross-platform application designed to empower farmers and administrators in the agricultural ecosystem. This unified digital platform streamlines crop management, order tracking, and seamless communication between farmers and buyers, while providing administrators with full control over users, products, and orders.

---

## 🌟 Key Features

- **📱 Cross-Platform Mobile App**: Built with React Native for farmers to manage crops and interact with buyers.
- **🖥️ Admin Web Dashboard**: React-based interface for administrators to oversee operations.
- **🔒 Secure Backend**: Node.js and Express.js API with JWT authentication and role-based access control.
- **💬 Real-Time Communication**: Integrated chat system for farmer-buyer interactions.
- **📊 Data Management**: Centralized handling of users, products, categories, and orders.
- **📸 Image Upload**: Camera and gallery integration for crop documentation.

---

## 🏗️ System Architecture

The system follows a robust **MVC (Model-View-Controller) Architecture** with **RESTful APIs**, ensuring scalability, maintainability, and security.

### 🔐 Security Features
- **JWT-Based Authentication** for secure user sessions
- **Role-Based Access Control (RBAC)** for Admin and Farmer roles
- **Data Sanitization & Validation** to prevent SQL injection and XSS attacks
- **CORS & HTTPS Policies** for secure data transmission

---

## 📱 Farmer Mobile App

### 🛠️ Technologies Used
- **React Native** – Cross-platform mobile development
- **Expo** – Simplified testing and camera/image picker integration
- **Axios** – Secure API communication

### ✨ Key Features
- **🏠 Farmer Dashboard**: Upload crops, track orders, and chat with buyers
- **🌱 Crop Upload**: Add crop details including name, quantity, price, and images
- **📦 Orders Screen**: Real-time viewing of buyer requests and order statuses
- **💬 Chat Screen**: Instant messaging for seamless farmer-buyer communication
- **🎨 User-Friendly Design**: Clean, responsive, and intuitive interface

---

## 🖥️ Admin Dashboard (Web)

### 🛠️ Technologies Used
- **React.js** – Frontend framework
- **CSS** – Styling and responsive design

### ✨ Core Functionalities
- **📈 Dashboard Overview**: Analytics on total users, products, orders, and categories
- **👥 User Management**: Add, edit, delete users and assign roles (Admin/User)
- **📦 Product Management**: Manage items, prices, stock, and availability
- **🏷️ Category Management**: Create and maintain product categories
- **📋 Order Management**: Track orders with statuses (Pending, Completed, Cancelled)

---

## 🚀 Backend (API Layer)

### 🛠️ Technologies Used
- **Node.js** – Server-side JavaScript runtime
- **Express.js** – Web application framework
- **MySQL** – Relational database
- **Sequelize ORM** – Database object-relational mapping

### ✨ Core Functionalities
- **👤 User & Farmer Management**: Registration, authentication, and profile management
- **🌾 Crop & Order Processing**: Handling crop uploads and order transactions
- **🔗 Integration**: Seamless connection between mobile app and admin dashboard
- **🛡️ Middleware**: Logging, validation, and performance monitoring

### 📡 API Design
- **RESTful API** with standardized JSON responses
- **Pagination, Filtering, and Error Handling** for efficient data retrieval

---

## 🔒 Security & Testing

- **🔑 JWT Authentication**: Secure session management and token-based access
- **🛡️ RBAC**: Restricted access based on user roles
- **🧹 Data Sanitization**: Protection against SQL injection and XSS attacks
- **🧪 API Testing**: Comprehensive testing using **Postman**

### 📊 Test Coverage Includes
- Status code validation (200, 400, 401, 500)
- Schema and data integrity checks
- Error handling and response time monitoring

---

##  Installation & Setup

### Prerequisites
- Node.js (v18.x or higher)
- MySQL (v8.0 or higher)
- Expo CLI (for mobile app development)

### Backend Setup
1. Navigate to `farmer-system-backend-main/`
2. Install dependencies: `npm install`
3. Configure database in `config/dbconfig.js`
4. Run migrations: `npx sequelize-cli db:migrate`
5. Start the server: `npm start`

### Frontend (Web) Setup
1. Navigate to `farmer-system-frontend-main/`
2. Install dependencies: `npm install`
3. Start the development server: `npm run dev`

### Mobile App Setup
1. Navigate to `FarmerApp-front-end/` or `Framer-App-Frontend/`
2. Install dependencies: `npm install`
3. Start Expo: `npx expo start`

---

## 📖 Usage

1. **For Farmers**: Download the mobile app, register, and start uploading crops.
2. **For Admins**: Access the web dashboard to manage users, products, and orders.
3. **API Integration**: Use the RESTful APIs for custom integrations.

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit changes: `git commit -m 'Add feature'`
4. Push to branch: `git push origin feature-name`
5. Submit a pull request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Team Contributions

*Special thanks to the development team for their dedication and hard work in building this agricultural support system.*

---

*Made with ❤️ for farmers worldwide*

| Team Member | Role | Responsibilities |
|--------------|------|------------------|
| **Dushani-Ekanayake** | Backend Developer & Tester | Node.js APIs, authentication, and testing |
| **Amenda-Welgama** | Backend Developer & Tester | Database integration, API logic, and validation |
| **Kasuntha-2002** | Frontend Developer (Web) | Admin dashboard UI and user management |
| **Dwijerathna** | Frontend Developer (Web) | Dashboard design, product & order management |
| **UNNuwantha** | Frontend Developer (Mobile App) | React Native app interface & feature implementation |

---

## Future Enhancements
-  AI-based crop disease detection  
-  Predictive analytics for yield forecasting  
-  Integration with logistics & payment systems  
-  Multilingual support  

---

## 📸 Screenshots

### 🖥️ Admin Dashboard
![Admin Dashboard Overview](screenshots/Admin%20dashboard/Screenshot%202025-10-27%20234347.png)
![User Management](screenshots/Admin%20dashboard/Screenshot%202025-10-27%20234419.png)
![Product Management](screenshots/Admin%20dashboard/Screenshot%202025-10-27%20234436.png)
![Order Management](screenshots/Admin%20dashboard/Screenshot%202025-10-27%20234451.png)

### 📱 Mobile App
![Farmer Dashboard](screenshots/mobile%20app/IMG-20251028-WA0008.jpg)
![Crop Upload](screenshots/mobile%20app/IMG-20251028-WA0009.jpg)
![Orders Screen](screenshots/mobile%20app/IMG-20251028-WA0010.jpg)
![Chat Screen](screenshots/mobile%20app/IMG-20251028-WA0013.jpg)

### 🧪 API Testing
![API Testing 1](screenshots/API%20testing/Screenshot%202025-10-27%20234828.png)
![API Testing 2](screenshots/API%20testing/Screenshot%202025-10-27%20234900.png)

---

## 🙏 Acknowledgements
Special thanks to our mentors and coordinators for their continuous guidance and support throughout the project.

---


