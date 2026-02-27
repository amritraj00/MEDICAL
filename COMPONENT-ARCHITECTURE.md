# MediTrack - Component Architecture

## 📊 Component Hierarchy

```
App
├── AuthContext Provider
│
├── Login Page
│   ├── Auth Background (gradient + pattern)
│   ├── Auth Card
│   │   ├── Logo Icon (Heart)
│   │   ├── Form
│   │   │   ├── Email Input (with Mail icon)
│   │   │   ├── Password Input (with Lock icon)
│   │   │   └── Submit Button
│   │   ├── Link to Register
│   │   └── Demo Credentials
│   │       ├── Patient Badge
│   │       └── Doctor Badge
│
├── Register Page
│   ├── Auth Background (gradient + pattern)
│   ├── Auth Card
│   │   ├── Logo Icon (Heart)
│   │   ├── Form
│   │   │   ├── Name Input (with User icon)
│   │   │   ├── Email Input (with Mail icon)
│   │   │   ├── Role Select (with Briefcase icon)
│   │   │   ├── Department Select (if doctor)
│   │   │   ├── Password Input (with Lock icon)
│   │   │   ├── Confirm Password Input (with Lock icon)
│   │   │   └── Submit Button
│   │   └── Link to Login
│
├── Patient Dashboard
│   ├── Dashboard Layout
│   │   ├── Sidebar (fixed left)
│   │   │   ├── Logo
│   │   │   └── Navigation Menu
│   │   │       ├── Book Appointment (Calendar icon)
│   │   │       └── My Appointments (FileText icon)
│   │   │
│   │   └── Dashboard Main
│   │       ├── Navbar (fixed top)
│   │       │   ├── Dashboard Title
│   │       │   └── Right Section
│   │       │       ├── Notification Button (Bell icon + badge)
│   │       │       ├── User Avatar (initials)
│   │       │       ├── User Details (name + role badge)
│   │       │       └── Logout Button (LogOut icon)
│   │       │
│   │       └── Dashboard Content
│   │           ├── Header (title + subtitle)
│   │           │
│   │           ├── Book Appointment Tab (activeTab === 'book')
│   │           │   └── Card
│   │           │       ├── Card Header (Plus icon + title)
│   │           │       ├── Alert (if message)
│   │           │       └── Form
│   │           │           ├── Department Select (Stethoscope icon)
│   │           │           ├── Doctor Select (User icon)
│   │           │           ├── Date Input (Calendar icon)
│   │           │           ├── Time Slot Select (Clock icon)
│   │           │           ├── Reason Textarea (FileText icon)
│   │           │           └── Submit Button
│   │           │
│   │           └── My Appointments Tab (activeTab === 'view')
│   │               └── Card
│   │                   ├── Card Header (FileText icon + count)
│   │                   │
│   │                   ├── Empty State (if no appointments)
│   │                   │   ├── Empty Icon (Calendar)
│   │                   │   ├── Title
│   │                   │   ├── Message
│   │                   │   └── CTA Button
│   │                   │
│   │                   └── Appointments Table
│   │                       └── Appointment Rows (grid layout)
│   │                           ├── Doctor Section
│   │                           │   ├── Doctor Avatar (User icon)
│   │                           │   ├── Doctor Name
│   │                           │   └── Department Badge
│   │                           ├── Details Section
│   │                           │   ├── Date (Calendar icon)
│   │                           │   └── Time (Clock icon)
│   │                           ├── Reason Section
│   │                           └── Status Badge
│
├── Doctor Dashboard
│   ├── Dashboard Layout
│   │   ├── Sidebar (fixed left)
│   │   │   ├── Logo
│   │   │   └── Navigation Menu
│   │   │       ├── All Appointments (FileText icon)
│   │   │       ├── Pending (Clock icon)
│   │   │       ├── Approved (CheckCircle icon)
│   │   │       └── Rejected (XCircle icon)
│   │   │
│   │   └── Dashboard Main
│   │       ├── Navbar (fixed top - same as Patient)
│   │       │
│   │       └── Dashboard Content
│   │           ├── Header (title + subtitle)
│   │           ├── Alert (if message)
│   │           │
│   │           ├── Stats Grid (4 cards)
│   │           │   ├── Total Card (Calendar icon, blue accent)
│   │           │   ├── Pending Card (Clock icon, amber accent)
│   │           │   ├── Approved Card (CheckCircle icon, green accent)
│   │           │   └── Rejected Card (XCircle icon, red accent)
│   │           │
│   │           └── Appointments Card
│   │               ├── Card Header
│   │               │   ├── Title (FileText icon)
│   │               │   └── Filter Buttons
│   │               │       ├── All (count)
│   │               │       ├── Pending (count)
│   │               │       ├── Approved (count)
│   │               │       └── Rejected (count)
│   │               │
│   │               ├── Empty State (if no appointments)
│   │               │   ├── Empty Icon (Calendar)
│   │               │   ├── Title
│   │               │   └── Message
│   │               │
│   │               └── Appointments Table
│   │                   └── Appointment Rows (grid layout)
│   │                       ├── Patient Section
│   │                       │   ├── Patient Avatar (User icon)
│   │                       │   ├── Patient Name
│   │                       │   └── Department Badge
│   │                       ├── Details Section
│   │                       │   ├── Date (Calendar icon)
│   │                       │   └── Time (Clock icon)
│   │                       ├── Reason Section
│   │                       ├── Status Badge
│   │                       └── Actions (if pending)
│   │                           ├── Approve Button (CheckCircle icon)
│   │                           └── Reject Button (XCircle icon)
```

---

## 🎨 Styling Architecture

```
CSS Structure
├── index.css (Global Styles)
│   ├── CSS Variables (colors, shadows)
│   ├── Reset & Base Styles
│   ├── Utility Classes (.btn, .card, .alert)
│   ├── Form Controls
│   ├── Badges
│   └── Spinner Animation
│
├── Auth.css (Login & Register)
│   ├── Auth Container (gradient background)
│   ├── Auth Background (pattern overlay)
│   ├── Auth Card (white card, shadow)
│   ├── Logo Styles
│   ├── Form Styles (icon inputs)
│   ├── Button Styles
│   ├── Demo Credentials
│   └── Responsive Media Queries
│
├── Sidebar.css (Navigation Sidebar)
│   ├── Sidebar Container (fixed left)
│   ├── Logo Section
│   ├── Navigation Items
│   ├── Active States
│   ├── Hover Effects
│   └── Responsive Collapse
│
├── Navbar.css (Top Navigation Bar)
│   ├── Navbar Container (fixed top)
│   ├── Navbar Content (flex layout)
│   ├── User Avatar
│   ├── Role Badge
│   ├── Notification Button
│   ├── Logout Button
│   └── Responsive Adjustments
│
└── Dashboard.css (Dashboard Pages)
    ├── Layout Structure
    │   ├── Dashboard Layout (flex)
    │   ├── Dashboard Main (sidebar offset)
    │   └── Dashboard Content (max-width)
    │
    ├── Components
    │   ├── Dashboard Header
    │   ├── Stats Grid & Cards
    │   ├── Filter Buttons
    │   ├── Appointment Table/Grid
    │   ├── Badges (status indicators)
    │   ├── Buttons (variants)
    │   ├── Forms (inputs, textareas)
    │   ├── Empty States
    │   ├── Loading States
    │   └── Alerts
    │
    └── Responsive Breakpoints
        ├── Desktop (>1024px)
        ├── Tablet (768px-1024px)
        ├── Mobile (480px-768px)
        └── Small Mobile (<480px)
```

---

## 🔄 State Management

```
AuthContext (Context API)
├── user (object)
│   ├── _id
│   ├── name
│   ├── email
│   ├── role ('patient' | 'doctor')
│   └── department (if doctor)
│
├── token (string)
│
├── login(userData, token)
│
└── logout()
```

```
Component State (useState)
├── PatientDashboard
│   ├── activeTab ('book' | 'view')
│   ├── appointments (array)
│   ├── doctors (array)
│   ├── filteredDoctors (array)
│   ├── loading (boolean)
│   ├── message (object: { type, text })
│   └── formData (object)
│
└── DoctorDashboard
    ├── appointments (array)
    ├── loading (boolean)
    ├── message (object: { type, text })
    └── filter ('all' | 'pending' | 'approved' | 'rejected')
```

---

## 🔌 API Integration

```
API Utils (frontend/src/utils/api.js)
├── authAPI
│   ├── register(userData)
│   └── login(credentials)
│
└── appointmentAPI
    ├── create(appointmentData)
    ├── getAll()
    ├── getDoctors()
    └── updateStatus(id, status)
```

---

## 📱 Responsive Behavior

```
Desktop (>1024px)
├── Sidebar: 280px wide, full menu
├── Navbar: Offset by sidebar width
├── Content: Max 1400px, centered
├── Stats: 4 columns
└── Appointments: 5-column grid

Tablet (768px-1024px)
├── Sidebar: 70px wide, icons only
├── Navbar: Offset by 70px
├── Content: Full width
├── Stats: 2 columns
└── Appointments: 3-column grid

Mobile (<768px)
├── Sidebar: Hidden (toggle menu)
├── Navbar: Full width
├── Content: Full width, 16px padding
├── Stats: 1 column
└── Appointments: 1 column (stacked)
```

---

## 🎯 Component Props

```jsx
// Sidebar Component
<Sidebar 
  activeTab={string}          // Current active filter/tab
  setActiveTab={function}     // Function to change tab
/>

// Navbar Component
<Navbar />                    // No props, uses AuthContext

// PatientDashboard
// No props, internal state management

// DoctorDashboard
// No props, internal state management
```

---

## 🎨 Design Tokens

```css
/* Colors */
--primary-color: #0f4c75
--primary-light: #3282b8
--primary-dark: #1b262c
--accent-color: #3aafa9
--accent-light: #2b7a78
--secondary-color: #10b981
--danger-color: #ef4444
--warning-color: #f59e0b
--info-color: #06b6d4

/* Spacing (8px grid) */
--space-xs: 4px
--space-sm: 8px
--space-md: 16px
--space-lg: 24px
--space-xl: 32px

/* Shadows */
--shadow: 0 1px 3px rgba(0,0,0,0.1)
--shadow-md: 0 4px 6px rgba(0,0,0,0.1)
--shadow-lg: 0 10px 15px rgba(0,0,0,0.1)
--shadow-xl: 0 20px 25px rgba(0,0,0,0.1)

/* Border Radius */
--radius-sm: 6px
--radius-md: 10px
--radius-lg: 16px
--radius-xl: 20px
```

---

## 🔐 Route Protection

```
Public Routes
├── /login
└── /register

Protected Routes (require authentication)
├── /patient/dashboard (role: patient)
└── /doctor/dashboard (role: doctor)

PrivateRoute Component
├── Checks for token in localStorage
├── Redirects to /login if not authenticated
└── Redirects to role-specific dashboard
```

---

## 📦 File Size Summary

```
Components
├── Sidebar.jsx         ~2KB
├── Navbar.jsx          ~2KB
├── Login.jsx           ~3KB
├── Register.jsx        ~4KB
├── PatientDashboard.jsx    ~8KB
└── DoctorDashboard.jsx     ~7KB

Styles
├── Sidebar.css         ~3KB
├── Navbar.css          ~4KB
├── Auth.css            ~6KB
└── Dashboard.css       ~15KB

Total Frontend Addition: ~54KB
```

---

**This architecture ensures:**
- ✅ Maintainability
- ✅ Scalability
- ✅ Reusability
- ✅ Performance
- ✅ Responsive Design
