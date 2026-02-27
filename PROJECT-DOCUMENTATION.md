# 📚 MediTrack - Complete Project Documentation

## 🎯 Project Submission Details

**Project Name:** MediTrack - Medical Appointment Management System  
**Submission Deadline:** 20 Feb 2026  
**Technology Stack:** MERN (MongoDB, Express, React, Node.js)  
**Build Tool:** Vite  
**Architecture:** MVC Pattern with Role-Based Access Control

---

## ✅ Requirements Completion Checklist

### Technical Requirements
- ✅ **Frontend:** React with Vite
- ✅ **Backend:** Node.js + Express
- ✅ **Database:** MongoDB
- ✅ **Architecture:** Proper MVC structure maintained
- ✅ **Folder Structure:** Clean and organized

### Database Implementation
- ✅ **User Schema** with all required fields:
  - name (String, required)
  - email (String, required, unique)
  - password (String, required, hashed with bcryptjs)
  - role (Enum: "patient", "doctor", default: "patient")
  - department (String, required for doctors)

- ✅ **Appointment Schema** with all required fields:
  - Department (dropdown selection)
  - Doctor name
  - Patient name
  - date (String, required)
  - timeSlot (String, required)
  - status (Enum: "pending", "approved", "rejected", default: "pending")
  - Additional: reason, patientId, doctorId for better functionality

### Authentication
- ✅ **Register API**
  - Prevents duplicate email registration
  - Saves user in database with hashed password
  - Returns success message with token
  - Validates role and department

- ✅ **Login API**
  - Validates email and password
  - Returns JWT token for authentication
  - Redirects based on user role

### API Endpoints
All required endpoints implemented:

1. **POST /api/auth/register** ✅
   - Register new patient or doctor
   - Validates unique email
   - Hashes password with bcryptjs

2. **POST /api/auth/login** ✅
   - Authenticates user
   - Returns JWT token
   - Validates credentials

3. **POST /api/appointments** ✅
   - Patient only
   - Creates new appointment
   - Validates doctor and time slot availability

4. **GET /api/appointments** ✅
   - Patient & Doctor
   - Returns filtered appointments based on role
   - Populated with user details

5. **PUT /api/appointments/:id** ✅
   - Doctor only
   - Approve/Reject appointments
   - Validates doctor authorization

**Additional Endpoints for Better Functionality:**
- GET /api/auth/me - Get current user
- GET /api/appointments/doctors - Get all doctors
- GET /api/appointments/doctors/:department - Get doctors by department

### Patient Functionalities
- ✅ Register and Login
- ✅ Book appointment with a doctor
  - Select department
  - Choose specific doctor
  - Pick date and time slot
  - Provide reason for visit
- ✅ View their own appointments
  - See all appointments with status
  - Filter by status (pending/approved/rejected)

### Doctor Functionalities
- ✅ Register with department and Login
- ✅ View appointments assigned to them
  - Dashboard with statistics
  - Filter by status
- ✅ Approve or reject appointment requests
  - One-click approve/reject
  - Real-time status updates

### Role-Based Access Control
- ✅ JWT-based authentication
- ✅ Protected routes on frontend
- ✅ Authorization middleware on backend
- ✅ Role-specific dashboards
- ✅ Automatic redirection based on role

---

## 🏗️ Architecture Overview

### MVC Pattern Implementation

**Models** (`backend/models/`)
- `User.js` - User schema with authentication methods
- `Appointment.js` - Appointment schema with validations

**Controllers** (`backend/controllers/`)
- `authController.js` - Authentication logic (register, login, getMe)
- `appointmentController.js` - Appointment management logic

**Views** (`frontend/src/pages/`)
- `Login.jsx` - Login interface
- `Register.jsx` - Registration interface
- `PatientDashboard.jsx` - Patient view
- `DoctorDashboard.jsx` - Doctor view

**Routes** (`backend/routes/`)
- `authRoutes.js` - Authentication endpoints
- `appointmentRoutes.js` - Appointment endpoints

---

## 📂 Complete File Structure

```
Medical Health System/
├── backend/
│   ├── controllers/
│   │   ├── authController.js          [Auth logic - register, login]
│   │   └── appointmentController.js   [Appointment CRUD operations]
│   ├── middleware/
│   │   └── authMiddleware.js          [JWT verification & role check]
│   ├── models/
│   │   ├── User.js                    [User schema with password hashing]
│   │   └── Appointment.js             [Appointment schema]
│   ├── routes/
│   │   ├── authRoutes.js              [Auth API routes]
│   │   └── appointmentRoutes.js       [Appointment API routes]
│   ├── node_modules/                  [Dependencies]
│   ├── .env                           [Environment variables]
│   ├── .gitignore
│   ├── package.json
│   ├── package-lock.json
│   └── server.js                      [Express server setup]
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.jsx             [Navigation component]
│   │   │   └── PrivateRoute.jsx       [Route protection]
│   │   ├── context/
│   │   │   └── AuthContext.jsx        [Global auth state]
│   │   ├── pages/
│   │   │   ├── Login.jsx              [Login page]
│   │   │   ├── Register.jsx           [Registration page]
│   │   │   ├── PatientDashboard.jsx   [Patient interface]
│   │   │   └── DoctorDashboard.jsx    [Doctor interface]
│   │   ├── styles/
│   │   │   ├── Auth.css               [Auth pages styling]
│   │   │   ├── Dashboard.css          [Dashboard styling]
│   │   │   └── Navbar.css             [Navbar styling]
│   │   ├── utils/
│   │   │   └── api.js                 [API configurations]
│   │   ├── App.jsx                    [Main app component]
│   │   ├── index.css                  [Global styles]
│   │   └── main.jsx                   [React entry point]
│   ├── node_modules/
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.js                 [Vite configuration]
│
├── README.md                           [Complete documentation]
├── QUICKSTART.md                       [Quick start guide]
├── PROJECT-DOCUMENTATION.md            [This file]
├── start-backend.bat                   [Backend starter script]
├── start-frontend.bat                  [Frontend starter script]
└── SETUP-COMPLETE.bat                  [Setup instructions]
```

---

## 🔐 Security Implementation

1. **Password Security**
   - Passwords hashed using bcryptjs (10 salt rounds)
   - Passwords never stored in plain text
   - Password validation on both client and server

2. **JWT Authentication**
   - Secure token generation with secret key
   - Token expiration: 30 days
   - Token stored in localStorage
   - Authorization header: Bearer token

3. **Route Protection**
   - Frontend: PrivateRoute component
   - Backend: protect middleware
   - Role-based access: restrictTo middleware

4. **Input Validation**
   - Required field validation
   - Email format validation
   - Password minimum length (6 characters)
   - Unique email constraint

---

## 🎨 UI/UX Features

### Professional Design
- Modern gradient theme (purple/blue)
- Responsive layout (mobile-friendly)
- Card-based interface
- Smooth animations and transitions
- Clear visual hierarchy

### User Experience
- Intuitive navigation
- Clear error messages
- Loading states
- Success notifications
- Status badges with colors
- Empty states with helpful messages

### Accessibility
- Semantic HTML
- Form labels
- Keyboard navigation
- Readable fonts and colors
- Proper contrast ratios

---

## 🔄 Application Flow

### Patient Journey
1. Register → Choose "Patient" role
2. Login with credentials
3. Redirected to Patient Dashboard
4. Book Appointment:
   - Select Department
   - Choose Doctor from that department
   - Select Date (future dates only)
   - Choose Time Slot
   - Enter Reason
5. Submit and view in "My Appointments"
6. Check status (pending/approved/rejected)

### Doctor Journey
1. Register → Choose "Doctor" role + Department
2. Login with credentials
3. Redirected to Doctor Dashboard
4. View Statistics:
   - Total appointments
   - Pending requests
   - Approved count
   - Rejected count
5. Review Appointments:
   - Filter by status
   - View patient details
   - Read reason for visit
6. Take Action:
   - Approve appointments
   - Reject appointments

---

## 🛠️ Technology Stack Details

### Backend Dependencies
```json
{
  "express": "^4.18.2",           // Web framework
  "mongoose": "^8.0.3",           // MongoDB ODM
  "bcryptjs": "^2.4.3",           // Password hashing
  "jsonwebtoken": "^9.0.2",       // JWT authentication
  "dotenv": "^16.3.1",            // Environment variables
  "cors": "^2.8.5",               // Cross-origin requests
  "express-validator": "^7.0.1"   // Input validation
}
```

### Frontend Dependencies
```json
{
  "react": "^18.2.0",             // UI library
  "react-dom": "^18.2.0",         // React DOM renderer
  "react-router-dom": "^6.21.1",  // Routing
  "axios": "^1.6.5"               // HTTP client
}
```

### Dev Dependencies
```json
{
  "nodemon": "^3.0.2",            // Auto-restart server
  "vite": "^5.0.11",              // Build tool
  "@vitejs/plugin-react": "^4.2.1" // React plugin for Vite
}
```

---

## 📊 Features Summary

### Core Features
✅ User Authentication (Register/Login)
✅ Role-Based Access Control
✅ JWT Token Management
✅ Password Encryption
✅ Department Management
✅ Doctor Assignment
✅ Appointment Booking
✅ Appointment Approval/Rejection
✅ Status Tracking
✅ Time Slot Management

### Advanced Features
✅ Dashboard Statistics (Doctor)
✅ Filter by Status
✅ Real-time Updates
✅ Responsive Design
✅ Professional UI
✅ Error Handling
✅ Loading States
✅ Form Validations
✅ Protected Routes
✅ Automatic Redirections

---

## 🚀 Deployment Ready

### Environment Configuration
- Development environment configured
- Production-ready structure
- Environment variables separated
- Git ignore configured

### Database
- MongoDB schema with indexes
- Referential integrity maintained
- Populated queries for efficiency

### Build Process
- Frontend: `npm run build` in frontend folder
- Backend: Production-ready Express setup
- Static file serving capability

---

## 📝 Testing Instructions

### Manual Testing Checklist

**Authentication:**
- [ ] Register as Patient
- [ ] Register as Doctor
- [ ] Login as Patient
- [ ] Login as Doctor
- [ ] Test duplicate email prevention
- [ ] Test password validation
- [ ] Test logout functionality

**Patient Features:**
- [ ] Book appointment with valid data
- [ ] Try booking with past date (should fail)
- [ ] Book multiple appointments
- [ ] View appointment list
- [ ] Check status badges

**Doctor Features:**
- [ ] View dashboard statistics
- [ ] View all appointments
- [ ] Filter by pending
- [ ] Approve an appointment
- [ ] Reject an appointment
- [ ] Verify can't modify others' appointments

**Security:**
- [ ] Access protected routes without login
- [ ] Patient tries to access doctor dashboard
- [ ] Doctor tries to access patient dashboard
- [ ] Test with invalid tokens

---

## 💡 Key Highlights

1. **Professional Grade Code**
   - Clean code structure
   - Proper error handling
   - Consistent naming conventions
   - Comments where needed

2. **Best Practices**
   - MVC architecture
   - RESTful API design
   - JWT authentication
   - Password hashing
   - Input validation
   - CORS configuration

3. **User Experience**
   - Intuitive interface
   - Clear feedback
   - Responsive design
   - Professional styling

4. **Scalability**
   - Modular structure
   - Reusable components
   - Separated concerns
   - Easy to extend

---

## 📞 Support & Troubleshooting

### Common Issues

**MongoDB Connection Failed:**
- Ensure MongoDB is running: `mongod`
- Check connection string in .env
- Verify port 27017 is available

**Backend Not Starting:**
- Check if port 5000 is available
- Verify all dependencies installed: `npm install`
- Check .env file exists

**Frontend Not Starting:**
- Check if port 3000 is available
- Verify all dependencies installed: `npm install`
- Clear browser cache

**CORS Errors:**
- Ensure backend is running on localhost:5000
- Check CORS configuration in server.js
- Verify API URLs in frontend/src/utils/api.js

---

## 🎓 Learning Outcomes

This project demonstrates:
- Full-stack MERN development
- Authentication and authorization
- Role-based access control
- RESTful API design
- React hooks and context
- State management
- Form handling
- Async operations
- Database modeling
- Security best practices

---

## 📄 Submission Checklist

- ✅ Complete source code
- ✅ README.md with documentation
- ✅ Setup instructions
- ✅ All required features implemented
- ✅ MVC architecture followed
- ✅ Database schemas defined
- ✅ API endpoints working
- ✅ Authentication implemented
- ✅ Role-based access working
- ✅ Professional UI/UX
- ✅ Error handling
- ✅ Code comments
- ✅ Git repository ready

---

**Project Status:** ✅ COMPLETE AND READY FOR SUBMISSION

**Created with:** React, Node.js, Express, MongoDB, Vite  
**Date:** February 2026  
**Project:** MediTrack - Graded Project 2
