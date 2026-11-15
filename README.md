# R&C Generator (வரவுகள் / வழங்கல்கள் தணிக்கை அறிக்கை செயலி)
### *Primary Milk Producers Cooperative Society Receipts & Charges Audit Suite*
**Official Public Releases & Download Center · Windows Desktop & Android**

[![Platform](https://img.shields.io/badge/Platform-Windows%20Desktop%20%7C%20Android-blue.svg)](#)
[![Release](https://img.shields.io/badge/Release-v1.0.0-success.svg)](https://github.com/Imagiyy/rcgenerator-releases/releases/latest)
[![Language](https://img.shields.io/badge/Languages-Tamil%20%7C%20English%20%7C%20Hindi-brightgreen.svg)](#)
[![Math](https://img.shields.io/badge/Arithmetic-Exact%20BigDecimal%20(Scale%202)-orange.svg)](#)
[![Audit](https://img.shields.io/badge/Audit-100%25%20Balanced%20%26%20Verified-success.svg)](#)

---

## 📥 Official Download Links (Version 1.0.0)

Download the latest version directly from the table below or visit the **[GitHub Releases Page](https://github.com/Imagiyy/rcgenerator-releases/releases/latest)**:

| Platform | Download Link | File Size | Description |
| :--- | :--- | :--- | :--- |
| **Windows Desktop (Executable)** | **[⬇ Download RCGenerator.exe](https://github.com/Imagiyy/rcgenerator-releases/releases/download/v1.0.0/RCGenerator.exe)** | 10.06 MB | Standalone Windows application. No installation required. |
| **Windows Desktop (Full Package)** | **[⬇ Download RCGenerator-Windows-1.0.0.zip](https://github.com/Imagiyy/rcgenerator-releases/releases/download/v1.0.0/RCGenerator-Windows-1.0.0.zip)** | 18.85 MB | Complete distribution zip containing `.exe`, `.bat` launcher, `.jar`, and documentation. |
| **Cross-Platform (Linux/Mac/Windows)** | **[⬇ Download RCGenerator-standalone-1.0.0.jar](https://github.com/Imagiyy/rcgenerator-releases/releases/download/v1.0.0/RCGenerator-standalone-1.0.0.jar)** | 10.00 MB | Runnable standalone Fat JAR with bundled TrueType fonts. |
| **Android Mobile App** | **[⬇ Download app-release.apk](https://github.com/Imagiyy/rcgenerator-releases/releases/download/v1.0.0/app-release.apk)** | 12.84 MB | Android application for tablets and smartphones (Android 8.0+). |

---

## 🚀 How to Run

### Windows Desktop:
1. Download **`RCGenerator.exe`** (or extract **`RCGenerator-Windows-1.0.0.zip`**).
2. Double-click **`RCGenerator.exe`** to start.
   - *Alternatively, double-click **`RCGenerator.bat`** which automatically verifies your environment and launches the app.*
3. **Requirements**: Windows 10, Windows 11, or Windows Server. Requires Java Runtime Environment (JRE 17 or higher, free download from [Adoptium](https://adoptium.net)).

### Linux / macOS Desktop:
Run the standalone JAR from your terminal or desktop environment:
```bash
java -jar RCGenerator-standalone-1.0.0.jar
```

### Android:
1. Download **`app-release.apk`** to your Android phone or tablet.
2. Tap the APK file to install (allow "Install from Unknown Sources" if prompted).
3. Open **R&C Generator** from your app drawer.

---

## 🌟 Key Highlights & Features

### 1. Trilingual Capability (தமிழ் | English | हिन्दी)
* Instant on-the-fly switching between **தமிழ் (Tamil)**, **English**, and **हिन्दी (Hindi)**.
* Embedded offline **Noto Sans Tamil** and **Noto Sans Devanagari** fonts ensure that complex conjunct characters (மெய், உயிர்மெய், संयुक्ताक्षर) shape accurately without missing glyphs.
* Multi-lingual exports in PDF and Excel matching departmental formats.

### 2. Complete 11 Interactive Audit Modules
```
┌────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 🥛 R&C GENERATOR  [ Society: TPD 728 Vellore ▼ ] [+ New]  [ Language: தமிழ் ▼ ] [✓ BALANCED] [PDF] [Excel]│
├────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ [🏠 Dashboard] [🏛 Setup] [🥛 Milk] [📈 Credit] [📉 Debit] [🏭 Union] [🏦 Bank] [📋 R&C] [📊 Sch] [🛡 Audit]│
└────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```
1. **🏠 Executive Dashboard**: Real-time balance verification pill, society profile summary, and cash & bank tie-out status.
2. **🏛 Society Profile Setup**: Multi-society switcher to manage, create, and audit multiple societies on one computer.
3. **🥛 Milk Stock Accounting**: Purchase litres, local sale, union dispatch, employee free milk, and automated shortage / excess valuation.
4. **📈 Day Book Credit (Part 1)**: Direct incomes and debtor/creditor collections with dynamic **"Others – Add Multiple Items"** support.
5. **📉 Day Book Debit (Part 2)**: Trade and establishment expenses, audit fees, debtor disbursements, and creditor settlements with dynamic **"Others"** support.
6. **🏭 Four-Quadrant Union Account**: Section B (previous year dues), Section C (current gross bill and Class A–E deductions), Section D (closing pending dues), and automatic bank receipt calculation.
7. **🏦 Bank & Cash Tie-out**: Reconciles Bank Passbook and Cash Book with R&C closing balances. Handles contra entries (withdrawals and direct cash deposits) automatically.
8. **📋 Official Comparative R&C Statement**: Official two-page comparative statement layout with S.No, Folio No, Particulars, Schedule No, Current Year, and Previous Year columns.
9. **📊 Itemized Schedules 1 through 9**: Detailed roll-forward schedules for Sundry Debtors (Sch 5), Sundry Creditors (Sch 6), Misc Incomes (Sch 1), Trade Expenses (Sch 8), and Establishment Expenses (Sch 9).
10. **🛡 Automated Audit Checks (Rules 1 to 10)**: 10 statutory validation rules evaluated automatically with color-coded status badges (Pass / Warning / Fail).
11. **⚙ Dynamic Posting Rules Engine**: Configurable mapping table allowing auditors to reassign transaction heads to different R&C lines or change debtor/creditor balance effects.

### 3. Exact Financial Mathematics
* Strict `BigDecimal` decimal arithmetic (scale 2, `HALF_UP`) guarantees zero floating-point rounding errors.
* Guaranteed equilibrium:
  $$\text{Total Receipts} + \text{Opening Balance} = \text{Total Payments} + \text{Closing Balance}$$

---

## 📄 Export Capabilities

* **A4 Landscape PDF Audit Report**: Professional, print-ready multi-page audit report formatted for official submission, complete with auditor sign-off blocks.
* **Excel XML Workbook (`.xml` / `.xls`)**: Multi-worksheet tabular reports compatible with Microsoft Excel, LibreOffice, and Google Sheets.

---

## 💬 Support & Issues

For bug reports, questions, or feature requests, please open an issue on the **[Issues Tab](https://github.com/Imagiyy/rcgenerator-releases/issues)**.
