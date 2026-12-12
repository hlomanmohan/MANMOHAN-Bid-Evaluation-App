# बोलपत्र मुल्याङ्कन — Bid Evaluation Desktop Application

> **(एक चरण एक खाम बिधि, अनुभव नचाँहिने, निर्माण र सामन खरिद सम्बन्धि सोझै खरिद, सिलबन्दी दरभाउपत्र र राष्ट्रिय प्रतिस्पर्धात्मक बोलपत्रका लागि उपयोगि)**  
> *Single-Stage Single-Envelope (1S1E) Public Procurement Bid Evaluation Application (No Experience Required) — Guided by Nepal's Public Procurement Act, 2063 & Public Procurement Regulations, 2064 (with 16th Amendment).*

---

## ✨ Key Features

- **🌐 Bilingual Interface (नेपाली / English):** Instant one-click language switcher in the header and login screen that updates the UI and generated reports simultaneously.
- **📊 Left-Sidebar Navigation & Live Progress Tracker:** All evaluation sections arranged cleanly on the left with real-time, cell-based percentage progress bars for each section and overall completion.
- **👥 High-Capacity Bidder Support:** Supports up to **500** hardcopy and e-GP bidders with synchronized counts across sections.
- **🕐 Nepali Clock Time Picker:** Interactive clock selector across all date/time fields that automatically attaches Nepali time-of-day prefixes (**बिहान**, **मध्यान्ह**, **दिउसो**, **साँझ**, **राति**).
- **👁 Dedicated Report Preview Tab:** Keeps generated reports hidden during data entry and unlocks formatted A4 previews only after required data is entered.
- **📄 Official Word (`.doc`), Excel (`.xls`), PDF & JSON Exports:**
  - Optional **Office Letter Pad (कार्यालयको लेटरप्याड)** upload embedded automatically into Word headers and report previews.
  - Word exports pre-formatted with **repeating page headers**, **0.5-inch margins** on all sides, **single-line** paragraph spacing, and **horizontally justified** text.
- **🔒 Offline-First Persistence & Admin Access Control:** Saves form data, user profiles, and sessions locally in `localStorage` with an embedded System Admin account and offline verification code system (`NP-XXXX-XXXX`).

---

## 📂 Evaluation Workflow Modules

1. **Bid Data Entry Sheet (बोलपत्र विवरण - BDS):** Procuring entity details, Office Letter Pad upload, project/budget parameters, and Bid Opening/Evaluation Committee setup.
2. **Section 1 — Submission Mode & Muchulka (खण्ड १):** Hardcopy Rule 59(4) `(क)`–`(ट)` Muchulka check (with separate columns for `(ज)`, `(झ)`, `(ञ)`, `(ट)`) and e-GP system-generated Muchulka upload.
3. **Section 2 — Completeness Examination (खण्ड २):** Rule 60 completeness checklist, optional PPMO Blacklist check (**कालो सुचिमा नपरेको** / **कालो सुचिमा परेको**), and Meeting Decision No. 1.
4. **Section 3 — Bid Security Examination (खण्ड ३):** Bid bond verification for eligible bidders and Meeting Decision No. 2.
5. **Section 4 — Detailed Financial Evaluation (खण्ड ४):** Price Bids, PPA Section 25(7b) >30% below-estimate check, BoQ Section & Sub-Section Comparative Chart, Financial Summary, and Meeting Decision No. 3.
6. **Section 5 — Report & Approval (खण्ड ५):** Bilingual Bid Evaluation Report, Rule 66 Submission Letter & Attachments, and Rule 67 Bid Approval Tippani.
7. **Report Preview Tab (प्रतिवेदन पूर्वावलोकन):** Centralized A4 preview, Office Letter Pad management, Print/Save PDF, and Word (`.doc`) export.

---

## 💻 Installation & Usage (PC Desktop App)

### Option 1: Download Pre-Built Windows Installer (GitHub Actions)
1. Open the **Actions** tab in this repository and select the latest successful **Build Windows Setup EXE** workflow run.
2. Download the **`Bid-Evaluation-Windows-Setup`** artifact ZIP.
3. Run **`Bid Evaluation Setup 1.0.0.exe`** to install on Windows (creates Start Menu & Desktop shortcuts), or run **`Bid Evaluation 1.0.0.exe`** directly as a portable app.

### Option 2: Build Locally from Source (Requires Node.js 20+)
```bash
npm install
npm start        # Run desktop app in development mode
npm run build    # Build Windows NSIS installer & portable .exe into dist/
