# 🔗 TrustChain – Building Trust Through Blockchain

**TrustChain Local Prototype** is a blockchain-inspired trust and credit management platform designed to help small businesses and vendors maintain transparent financial records, manage customer credit, and establish digital trust scores.

The platform combines customer management, credit tracking, sales monitoring, and blockchain-based record verification to provide a more transparent approach to business finance.

## 🚀 Key Features

### 1. Vendor Authentication
- Vendor registration and login.
- Secure password authentication.
- JWT-based authentication.
- Vendor-specific data access.

### 2. Customer Management
- Add and manage customer profiles.
- Store customer contact information.
- Maintain customer-specific records.
- Delete customer records.

### 3. Credit & Loan Management
- Record customer credit transactions.
- Track outstanding credit amounts.
- Set repayment due dates.
- Mark credit transactions as paid.
- Monitor repayment status.

### 4. Blockchain-Based Ledger
- Maintain a blockchain-style transaction ledger.
- Record important business activities.
- Store transaction history using linked blocks.
- Verify the integrity of the blockchain.
- Detect unauthorized changes to recorded transactions.

### 5. Trust Score System
- Calculate a vendor trust score.
- Evaluate business-related financial activity.
- Generate trust score classifications.
- Display score breakdowns to improve transparency.

### 6. Sales & Business Analytics
- Record business sales.
- Track different payment modes.
- Monitor business performance.
- Display dashboard KPIs.

### 7. Tamper Detection
- Identify unauthorized modifications.
- Verify the integrity of stored records.
- Provide tamper-detection functionality through dedicated backend routes.

### 8. Dashboard
- View business statistics.
- Monitor customers and credit transactions.
- Access the ledger.
- View trust score information.

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Database | SQLite |
| ORM | SQLAlchemy |
| Data Validation | Pydantic |
| Authentication | JWT, Python-JOSE |
| Password Security | Passlib |
| Blockchain | Custom Python implementation |
| API Documentation | Swagger UI |

## 📂 Project Structure

```text
TrustChain_Local_fFnal_Prototype/
│
├── Backend/
│   └── Backend-related files
│
├── Frontend/
│   └── Frontend-related files
│
├── requirements/
│
├── main.py
├── routes.py
├── auth.py
├── blockchain.py
├── config.py
├── crud.py
├── database.py
├── models.py
├── schemas.py
├── trustscore.py
├── tamper.py
│
├── requirements.txt
├── trustchain.db
│
├── Index.html
├── dashboard.html
├── customers.html
├── ledger.html
├── loan.html
├── trustscore.html
│
├── script.js
└── style.css
```

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- Python 3.9 or later
- Git
- A modern web browser

### Step 1: Clone the Repository

```bash
git clone https://github.com/SAKSHAM-YADAVV/TrustChain_Local_fFnal_Prototype.git
```

### Step 2: Navigate to the Project

```bash
cd TrustChain_Local_fFnal_Prototype
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Start the Backend Server

```bash
uvicorn main:app --reload
```

The backend should now be accessible at:

```text
http://127.0.0.1:8000
```

### Step 6: Access API Documentation

FastAPI automatically provides interactive API documentation.

Open:

```text
http://127.0.0.1:8000/docs
```

You can explore and test the available API endpoints through Swagger UI.

### Step 7: Launch the Frontend

Open the frontend entry point (`Index.html`) using your browser or configure a local static web server to serve the frontend files.

Ensure the frontend API configuration points to the running backend URL.

---

## 🔌 API Overview

The backend exposes REST API endpoints for the application's core functionality.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Backend status |
| GET | `/health` | Health check |
| POST | `/auth/signup` | Vendor registration |
| POST | `/auth/login` | Vendor login |
| GET | `/auth/me` | Get vendor profile |
| POST | `/customers` | Add customer |
| GET | `/customers` | List customers |
| DELETE | `/customers/{customer_id}` | Delete customer |
| POST | `/credits` | Create credit record |
| GET | `/credits` | List credit records |
| POST | `/credits/{credit_id}/paid` | Mark credit as paid |
| POST | `/sales` | Record a sale |
| GET | `/sales` | List sales |
| GET | `/kpis` | Business statistics |
| GET | `/trustscore` | Calculate trust score |
| GET | `/chain/verify/me` | Verify blockchain integrity |

**Note:** Most business-related endpoints require vendor authentication.

## 🔐 Security & Data Integrity

TrustChain incorporates several mechanisms to improve the reliability of business records:

- JWT-based authentication for protected endpoints.
- Password hashing for account security.
- Vendor-specific data access.
- Blockchain-style transaction recording.
- Hash-based chain verification.
- Tamper-detection mechanisms.

## 🎯 Project Objectives

1. Improve transparency in small-business credit management.
2. Maintain reliable and verifiable transaction histories.
3. Encourage responsible credit and repayment practices.
4. Establish digital trust scores for vendors.
5. Provide an accessible business management platform.
6. Reduce the possibility of unnoticed manipulation of financial records.

## 🔮 Future Enhancements

- Integration with real blockchain networks.
- AI-powered credit risk assessment.
- Advanced financial analytics and reporting.
- Automated repayment reminders.
- Multi-vendor trust comparison.
- Cloud-based database integration.
- Enhanced security and role-based access control.

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

1. Fork this repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push the branch.
5. Submit a Pull Request.

## 📜 License

This project is currently a prototype. A formal open-source license can be added when the project license is decided.

## 👨‍💻 Author

**Saksham Yadav**

GitHub: [@SAKSHAM-YADAVV](https://github.com/SAKSHAM-YADAVV)

---

⭐ If you find this project interesting, consider giving the repository a star!

**TrustChain – Building a More Transparent and Trustworthy Financial Ecosystem.**
