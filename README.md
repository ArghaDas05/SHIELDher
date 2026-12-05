# SHIELDher
AI-powered women safety and emergency assistance system

File structure:-

SHEieldHer/
│
├── index.php
├── README.md
├── .gitignore
├── .env.example
│
│
├── frontend/
│   │
│   ├── assets/
│   │   ├── css/
│   │   │   ├── style.css
│   │   │   ├── auth.css
│   │   │   ├── dashboard.css
│   │   │   └── responsive.css
│   │   │
│   │   ├── js/
│   │   │   ├── main.js
│   │   │   ├── location.js
│   │   │   ├── sos.js
│   │   │   └── map.js
│   │   │
│   │   └── images/
│   │       ├── logo.png
│   │       └── backgrounds/
│   │
│   ├── components/
│   │   ├── header.php
│   │   ├── footer.php
│   │   ├── navbar.php
│   │   └── sidebar.php
│   │
│   └── pages/
│       ├── home.php
│       ├── about.php
│       ├── contact.php
│       ├── login.php
│       ├── register.php
│       ├── dashboard.php
│       ├── profile.php
│       ├── emergency_contacts.php
│       ├── emergency.php
│       ├── safety_map.php
│       ├── risk_prediction.php
│       └── incident_report.php
│
│
├── backend/
│   │
│   ├── config/
│   │   ├── database.php
│   │   └── app.php
│   │
│   ├── controllers/
│   │   ├── AuthController.php
│   │   ├── UserController.php
│   │   ├── EmergencyController.php
│   │   ├── ContactController.php
│   │   ├── LocationController.php
│   │   ├── RiskController.php
│   │   └── ReportController.php
│   │
│   ├── models/
│   │   ├── User.php
│   │   ├── EmergencyContact.php
│   │   ├── EmergencyAlert.php
│   │   ├── RiskPrediction.php
│   │   └── IncidentReport.php
│   │
│   ├── services/
│   │   ├── AuthService.php
│   │   ├── EmailService.php
│   │   ├── LocationService.php
│   │   └── AIService.php
│   │
│   ├── middleware/
│   │   ├── auth.php
│   │   └── admin.php
│   │
│   └── actions/
│       ├── login_action.php
│       ├── register_action.php
│       ├── logout_action.php
│       ├── sos_action.php
│       └── report_action.php
│
│
├── database/
│   ├── sheieldher.sql
│   ├── tables/
│   │   ├── users.sql
│   │   ├── emergency_contacts.sql
│   │   ├── emergency_alerts.sql
│   │   ├── risk_predictions.sql
│   │   └── incident_reports.sql
│   │
│   └── README.md
│
│
├── admin/
│   ├── dashboard.php
│   ├── users.php
│   ├── emergency_alerts.php
│   ├── incident_reports.php
│   └── risk_records.php
│
│
├── ai_service/
│   │
│   ├── app.py
│   ├── requirements.txt
│   │
│   ├── models/
│   │   └── .gitkeep
│   │
│   ├── dataset/
│   │   └── .gitkeep
│   │
│   ├── prediction/
│   │   ├── predict.py
│   │   └── preprocess.py
│   │
│   └── training/
│       └── train_model.py
│
│
├── storage/
│   ├── reports/
│   │   └── .gitkeep
│   └── logs/
│       └── .gitkeep
│
│
└── docs/
    ├── project_overview.md
    ├── database_design.md
    └── system_architecture.md
