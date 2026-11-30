# Career Expert Global Solution (CEGS) – Candidate Registration Portal

A simple, premium, and fully functional candidate registration and resume collection platform for **Career Expert Global Solution (CEGS)** based in Bangalore, India.

---

## 📌 Platform Overview

- **Core Functionality**: Candidate registration and resume document collection.
- **Design & Theme**: Premium black, gold (`#D4AF37`), and white palette. Responsive across desktop, tablet, and mobile.
- **No Complex Overhead**: 
  - ❌ No candidate login or user accounts
  - ❌ No candidate dashboard
  - ❌ No job listings or vacancy ads
  - ✅ Direct public candidate registration accessible to everyone.
  - ✅ Simple, protected staff administration console for authorized CEGS team members to view candidate details, search/filter, download resumes, and export records to Excel.

---

## 🏛️ Website Architecture & Sections

### 1. Header & Branding
- **CEGS Logo Placeholder**: Clean, corporate gold-embossed emblem with company title.
- **Company Name**: Career Expert Global Solution (CEGS).

### 2. Home Page & Welcome Section
- Company introduction highlighting CEGS's recruitment and staffing mission.
- **Social Media Links** (Configurable):
  - **Instagram**: Opens in a new tab (`target="_blank"`).
  - **LinkedIn**: Opens in a new tab (`target="_blank"`).
- **Candidate Registration Action**: Smooth scrolls directly to the registration form.

### 3. Candidate Registration Form
Includes all requested sections with clean client & server validation:

#### Personal Information:
- **Full Name** *(Required)*
- **Mobile Number** *(Required)*
- **WhatsApp Number** *(Optional)*
- **Email Address** *(Required, format & duplicate verified)*
- **Date of Birth** *(Optional)*
- **Gender** *(Optional)*
- **Current Location** *(Required)*

#### Education Information:
- **Highest Qualification** *(Required)*
- **College Name**
- **University Name**
- **Year of Passing** *(Required)*
- **Specialization**

#### Professional Information:
- **Candidate Type** *(Fresher / Experienced, Required)*
- **Total Work Experience**
- **Previous Company Name** *(Optional)*
- **Previous Job Role** *(Optional)*
- **Skills**
- **Languages Known**
- **Preferred Work Location**

#### Resume Document Upload:
- **Accepted formats**: PDF, DOC, DOCX.
- **Size constraint**: 5 MB maximum upload limit.
- **Real-time file status**: Displays file name and size with replacement capabilities before submission.

#### Additional Information:
- **Discovery Source**: Instagram, LinkedIn, Facebook, WhatsApp, College, Friends, Website, Other.
- **Privacy Consent**: Mandatory confirmation checkbox.

#### Submission Confirmation:
- Prevents accidental duplicates based on verified email.
- Generates a unique registration ID (e.g., `CEGS-2026-XXXXX`).
- Displays exact confirmation:
  > *"Thank you for registering with Career Expert Global Solution! Your details and resume have been submitted successfully."*

---

## 🔐 Staff Data Access (Protected Admin Console)

Authorized CEGS staff can securely review and retrieve submitted candidate data:
- **Staff Access URL**: `http://localhost:5173/admin/login`
- **Default Staff Credentials**:
  - **Email**: `admin@cegs.in`
  - **Password**: `Admin@CEGS2026`
- **Features in Staff Console**:
  - Search candidates by Registration ID, Name, Email, Mobile, Location, or Skills.
  - Filter candidates by type (Fresher / Experienced).
  - Inspect complete personal, educational, and professional candidate details.
  - Download attached candidate resume files securely.
  - Export the candidate database to **Excel (.xlsx)**.
  - Delete individual candidate records with confirmation.

---

## ⚙️ Environment Variables

Configured in `.env`:
```env
PORT=5000
NODE_ENV=development
JWT_SECRET=cegs_super_secure_jwt_secret_key_2026_bangalore_recruitment
ADMIN_EMAIL=admin@cegs.in
ADMIN_PASSWORD=Admin@CEGS2026
CEGS_INSTAGRAM_URL=https://www.instagram.com/careerexpertglobalsolution/
CEGS_LINKEDIN_URL=https://www.linkedin.com/company/career-expert-global-solution/
MONGODB_URI=
```
*Note: If `MONGODB_URI` is left blank, the portal runs on an embedded in-memory MongoDB server for zero-configuration testing. When deploying to production, point this to your MongoDB connection string.*

---

## 🚀 Running the Project

### Start Backend API:
```bash
node server/server.js
# Runs on http://localhost:5000
```

### Start Frontend UI:
```bash
cd client
npm run dev
# Runs on http://localhost:5173
```
