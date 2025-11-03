IMCB Smart Campus System
A comprehensive web-based college management system built with MERN stack (MongoDB, Express.js, React.js, Node.js) for Islamabad Model College for Boys (IMCB).
📋 Table of Contents

Features
Tech Stack
System Requirements
Installation
Configuration
Running the Application
Project Structure
API Documentation
Testing
Deployment
Contributing

✨ Features
Core Modules

User Management System

Secure authentication with JWT
Role-based access control (Admin, Teacher, Student)
Profile management
Password reset functionality


Timetable Management System

Create and manage academic timetables
Automatic conflict detection
View timetables by class, teacher, or room
Notifications for timetable changes


Attendance Management System

Mark daily attendance
Track attendance percentage
Identify defaulters (below threshold)
Generate attendance reports


Result Management System

Enter and manage exam marks
Automatic grade calculation
Result approval workflow
Publish results with notifications
Generate report cards


Notification & Reporting System

In-app notifications
Email and SMS alerts (placeholder)
Generate PDF and Excel reports
Dashboard analytics



🛠 Tech Stack
Backend

Node.js - Runtime environment
Express.js - Web framework
MongoDB - Database
Mongoose - ODM
JWT - Authentication
Bcrypt - Password hashing
PDFKit - PDF generation
ExcelJS - Excel export

Frontend

React.js - UI library
React Router - Routing
Axios - HTTP client
Tailwind CSS - Styling
Recharts - Data visualization
React Hot Toast - Notifications

💻 System Requirements

Node.js v16.x or higher
MongoDB v5.x or higher
npm v8.x or higher
Git

📦 Installation
1. Clone the Repository
bashgit clone https://github.com/your-org/imcb-smart-campus.git
cd imcb-smart-campus
2. Backend Setup
bash# Navigate to server directory
cd server

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Edit .env with your configuration
nano .env
3. Frontend Setup
bash# Navigate to client directory
cd ../client

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Edit .env with your configuration
nano .env
4. Database Setup
Option A: Local MongoDB
bash# Start MongoDB service
sudo systemctl start mongodb

# Or if using MongoDB on macOS
brew services start mongodb-community
Option B: MongoDB Atlas (Cloud)

Create account at MongoDB Atlas
Create a new cluster
Get connection string
Update MONGODB_URI in server/.env

⚙️ Configuration
Backend Environment Variables
Create server/.env file:
env# Server Configuration
NODE_ENV=development
PORT=5000

# Database
MONGODB_URI=mongodb://localhost:27017/imcb_smart_campus

# JWT
JWT_SECRET=your_super_secret_jwt_key_change_in_production
JWT_EXPIRE=7d

# Session
SESSION_TIMEOUT=600000

# Email (Optional)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
EMAIL_FROM=IMCB Smart Campus <noreply@imcb.edu.pk>

# Frontend URL
CLIENT_URL=http://localhost:3000
Frontend Environment Variables
Create client/.env file:
envREACT_APP_API_URL=http://localhost:5000/api
REACT_APP_APP_NAME=IMCB Smart Campus
🚀 Running the Application
Development Mode
Terminal 1 - Backend:
bashcd server
npm run dev
Backend will run on http://localhost:5000
Terminal 2 - Frontend:
bashcd client
npm start
Frontend will run on http://localhost:3000
Production Mode
Backend:
bashcd server
npm start
Frontend:
bashcd client
npm run build
# Serve the build folder with a static server
📁 Project Structure
imcb-smart-campus/
├── server/                      # Backend application
│   ├── config/                  # Configuration files
│   │   ├── database.js         # MongoDB connection
│   │   └── constants.js        # App constants
│   ├── models/                  # Mongoose models
│   │   ├── User.js
│   │   ├── Student.js
│   │   ├── Teacher.js
│   │   ├── Class.js
│   │   ├── Subject.js
│   │   ├── Timetable.js
│   │   ├── Attendance.js
│   │   ├── Exam.js
│   │   ├── Result.js
│   │   └── Notification.js
│   ├── controllers/             # Business logic
│   │   ├── authController.js
│   │   ├── userController.js
│   │   ├── timetableController.js
│   │   ├── attendanceController.js
│   │   ├── resultController.js
│   │   └── notificationController.js
│   ├── routes/                  # API routes
│   │   ├── authRoutes.js
│   │   ├── userRoutes.js
│   │   ├── timetableRoutes.js
│   │   ├── attendanceRoutes.js
│   │   ├── resultRoutes.js
│   │   └── notificationRoutes.js
│   ├── middleware/              # Custom middleware
│   │   ├── auth.js
│   │   ├── roleCheck.js
│   │   ├── errorHandler.js
│   │   └── validation.js
│   ├── utils/                   # Utility functions
│   │   ├── helpers.js
│   │   ├── pdfGenerator.js
│   │   ├── excelExporter.js
│   │   ├── emailService.js
│   │   └── smsService.js
│   ├── .env.example
│   ├── package.json
│   └── server.js               # Entry point
│
├── client/                      # Frontend application
│   ├── public/
│   ├── src/
│   │   ├── components/         # Reusable components
│   │   │   ├── common/
│   │   │   ├── dashboard/
│   │   │   ├── timetable/
│   │   │   ├── attendance/
│   │   │   └── results/
│   │   ├── pages/              # Page components
│   │   │   ├── Login.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── admin/
│   │   │   ├── teacher/
│   │   │   └── student/
│   │   ├── context/            # React Context
│   │   │   └── AuthContext.jsx
│   │   ├── services/           # API services
│   │   │   └── api.js
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── index.jsx
│   ├── .env.example
│   ├── package.json
│   └── tailwind.config.js
│
└── README.md
📚 API Documentation
Authentication Endpoints
POST /api/auth/register
Register a new user
Request Body:
json{
  "email": "user@example.com",
  "password": "password123",
  "role": "student",
  "firstName": "John",
  "lastName": "Doe",
  "phoneNumber": "+92-300-1234567"
}
Response:
json{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "user": { ... },
    "token": "jwt_token_here"
  }
}
POST /api/auth/login
Login user
Request Body:
json{
  "email": "user@example.com",
  "password": "password123"
}
Response:
json{
  "success": true,
  "message": "Login successful",
  "data": {
    "user": { ... },
    "profile": { ... },
    "token": "jwt_token_here"
  }
}
Timetable Endpoints
POST /api/timetable
Create timetable entry (Admin only)
Headers:
Authorization: Bearer <token>
Request Body:
json{
  "class": "class_id",
  "section": "A",
  "subject": "subject_id",
  "teacher": "teacher_id",
  "day": "monday",
  "startTime": "09:00",
  "endTime": "10:00",
  "room": "Room 101"
}
GET /api/timetable/class/:classId/:section
Get timetable by class
Query Parameters:

day (optional): Filter by specific day

Attendance Endpoints
POST /api/attendance/mark
Mark attendance (Teacher only)
Request Body:
json{
  "classId": "class_id",
  "section": "A",
  "subject": "subject_id",
  "date": "2025-04-29",
  "attendanceList": [
    {
      "studentId": "student_id",
      "status": "present",
      "remarks": "Optional remarks"
    }
  ]
}
GET /api/attendance/student/:studentId
Get student attendance
Query Parameters:

subject: Filter by subject
startDate: Filter by date range
endDate: Filter by date range

Result Endpoints
POST /api/results
Enter result (Teacher only)
Request Body:
json{
  "student": "student_id",
  "exam": "exam_id",
  "subject": "subject_id",
  "marks": {
    "obtained": 85,
    "total": 100
  }
}
GET /api/results/student/:studentId
Get student results
Query Parameters:

examId (optional): Filter by exam

Notification Endpoints
POST /api/notifications
Create notification
Request Body:
json{
  "title": "Important Notice",
  "message": "Exam schedule updated",
  "type": "general",
  "targetRole": "student",
  "priority": "high"
}
GET /api/notifications
Get user notifications
Query Parameters:

page: Page number (default: 1)
limit: Items per page (default: 20)
unreadOnly: true/false

🧪 Testing
Backend Tests
bashcd server
npm test
Frontend Tests
bashcd client
npm test
🌐 Deployment
Backend Deployment (Heroku)
bash# Login to Heroku
heroku login

# Create app
heroku create imcb-smart-campus-api

# Add MongoDB add-on
heroku addons:create mongolab

# Set environment variables
heroku config:set JWT_SECRET=your_secret
heroku config:set NODE_ENV=production

# Deploy
git push heroku main
Frontend Deployment (Vercel/Netlify)
Vercel:
bashcd client
npm install -g vercel
vercel --prod
Netlify:
bashcd client
npm run build
# Upload 'build' folder to Netlify
🔐 Default Admin Credentials
After seeding the database:
Email: admin@imcb.edu.pk
Password: Admin@123
⚠️ IMPORTANT: Change default credentials in production!
📊 Sample Data Seeds
Located in server/seeds/ directory:
bashcd server
node seeds/seedData.js
This will populate the database with:

1 Admin user
10 Teachers
100 Students
5 Programs
20 Subjects
15 Classes
Sample timetable entries

🐛 Troubleshooting
MongoDB Connection Issues
bash# Check if MongoDB is running
sudo systemctl status mongodb

# Or for macOS
brew services list
Port Already in Use
bash# Kill process on port 5000
lsof -ti:5000 | xargs kill -9

# Kill process on port 3000
lsof -ti:3000 | xargs kill -9
Dependencies Issues
bash# Clear npm cache
npm cache clean --force

# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
📝 License
This project is licensed under the MIT License.
👥 Contributors

Tayyab Azad - Backend Developer
Syeda Khadija Batool - Frontend Developer

📧 Support
For support, email support@imcb.edu.pk or create an issue in the repository.
🙏 Acknowledgments

IMCB Administration
Faculty and Staff
All contributors and testers


Version: 1.1
Last Updated: April 29, 2025
Status: Production Ready ✅
