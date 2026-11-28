# 🥛 R&C Generator
### வரவுகள் / வழங்கல்கள் தணிக்கை அறிக்கை செயலி

Bilingual (Tamil & English) Receipts and Charges (`வரவுகள் / வழங்கல்கள்`) cooperative audit suite for Primary Milk Producers Cooperative Societies (MPCS) across Windows Desktop, Linux/macOS (JVM), and Android.

[![Release](https://img.shields.io/badge/Release-v1.0.0-15803d?style=for-the-badge)](https://github.com/Imagiyy/MPCS-Receipts-Charges-Desktop-Android/releases/tag/v1.0.0)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20JVM%20%7C%20Android-2563eb?style=for-the-badge)](https://github.com/Imagiyy/MPCS-Receipts-Charges-Desktop-Android/releases/latest)
[![Arithmetic](https://img.shields.io/badge/Math-BigDecimal%20(Scale%202)-0f766e?style=for-the-badge)](#key-features)
[![License](https://img.shields.io/badge/License-Freeware-475569?style=for-the-badge)](#license--contact)

```text
┌──────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 🥛 R&C GENERATOR [ Society: TPD 728 ▼ ] [+ New] [ Language: தமிழ் ▼ ] [✓ BALANCED] [PDF] [Excel] │
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│ [Dashboard] [Setup] [Milk] [Credit] [Debit] [Union] [Bank] [R&C Statement] [Schedules] [Audit]   │
└──────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## ⚡ Quickstart & Downloads (`v1.0.0`)

Download your package from [GitHub Releases v1.0.0](https://github.com/Imagiyy/MPCS-Receipts-Charges-Desktop-Android/releases/tag/v1.0.0) and launch directly:

| Platform | Package | Size | When to Use | Download |
| :--- | :--- | ---: | :--- | :--- |
| **Windows** | `RCGenerator.exe` | 9.97 MiB | Standalone desktop executable (requires JRE 17+) | [Download .exe](https://github.com/Imagiyy/MPCS-Receipts-Charges-Desktop-Android/releases/download/v1.0.0/RCGenerator.exe) |
| **Windows** | `RCGenerator-Windows-1.0.0.zip` | 9.35 MiB | Complete bundle with `.exe`, `.bat` Java checker & `.jar` | [Download .zip](https://github.com/Imagiyy/MPCS-Receipts-Charges-Desktop-Android/releases/download/v1.0.0/RCGenerator-Windows-1.0.0.zip) |
| **Cross-Platform** | `RCGenerator-standalone-1.0.0.jar` | 9.91 MiB | Runnable Fat JAR for Windows / Linux / macOS | [Download .jar](https://github.com/Imagiyy/MPCS-Receipts-Charges-Desktop-Android/releases/download/v1.0.0/RCGenerator-standalone-1.0.0.jar) |
| **Android** | `app-release.apk` | 12.75 MiB | Android phones & tablets (Android 8.0+) | [Download .apk](https://github.com/Imagiyy/MPCS-Receipts-Charges-Desktop-Android/releases/download/v1.0.0/app-release.apk) |

```bash
# Run the cross-platform desktop Fat JAR (requires Java 17+)
java -jar RCGenerator-standalone-1.0.0.jar
```

<details>
<summary>🛠️ Runtime prerequisites, 11 audit modules, and official SHA-256 checksums</summary>

### Prerequisites & Running
- **Desktop (Windows / Linux / macOS):** Requires **Java Runtime Environment (JRE 17+)** (available from [Adoptium](https://adoptium.net)). Inside the Windows ZIP, `RCGenerator.bat` validates your Java runtime automatically before launching.
- **Android:** Enable **Install unknown apps** when opening `app-release.apk`.

### Official SHA-256 Checksums (`v1.0.0`)
| Asset | SHA-256 Digest |
| :--- | :--- |
| `RCGenerator.exe` | `5a3c271b886dfbbac92070402558ae5dc5d0f191771c33e14728e9724b802999` |
| `RCGenerator-Windows-1.0.0.zip` | `50591cedb23978012d127cfc83dad01b46f02ba4ed0dcba4d0c386e9f8b00a67` |
| `RCGenerator-standalone-1.0.0.jar` | `e243cb6ba037f62ad110a9a8e74ab1592436da667e1215e700d00da58f93f575` |
| `app-release.apk` | `89ef1172eecd0d080ce9105d5139df0d55558d4ce14e30bfe38c257533ebee62` |

### 11 Included Cooperative Audit Modules
Dashboard · Society Setup · Milk Stock Accounting · Day Book Credit (Part 1) · Day Book Debit (Part 2) · Four-Quadrant Union Account · Bank & Cash Tie-out · Comparative R&C Statement · Schedules 1–9 (Debtors/Creditors/Expenses) · 10 Statutory Audit Checks · Dynamic Posting Rules Engine

</details>

---

## ✨ Key Features

- **Exact `BigDecimal` Ledger Math:** Enforces `Total Receipts + Opening Balance = Total Payments + Closing Balance` down to `₹ 0.00` variance.
- **Bilingual UI & Exports (தமிழ் / English):** Instant header toggle with bundled offline `Noto Sans Tamil` shaping for conjunct characters.
- **Statutory A4 Landscape PDF & Excel XML:** Generates multi-page print-ready PDF audit books and multi-sheet `.xml`/`.xls` workbooks.
- **Multi-Society Management:** Audit and switch between multiple MPCS societies locally without external connectivity.

---

## 📄 License & Contact

**Freeware — All Rights Reserved © 2026 [Imagiyy](https://github.com/Imagiyy).**  
This public repository hosts compiled binary releases and documentation only (source code is maintained privately).

- **Bug Reports & Requests:** Open an issue in [Imagiyy/MPCS-Receipts-Charges-Desktop-Android/issues](https://github.com/Imagiyy/MPCS-Receipts-Charges-Desktop-Android/issues)
- **Direct Contact:** [zuwiabrar@gmail.com](mailto:zuwiabrar@gmail.com)
