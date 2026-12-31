# डिजिटल साथी — Digital Saathi

A bilingual (**Marathi** & **Hindi**) digital literacy web and Android application built to help rural and local-language users safely navigate smartphones, digital payments, cyber security, government schemes, online learning, agriculture updates, and job portals.

- **Live Web App:** https://admirable-peony-4841f3.netlify.app/

## Repository Structure

| Path | Description |
| :--- | :--- |
| `digital-saathi.html` | Production single-file web application (matches the live Netlify deployment) |
| `digital saathi.apk` | Android APK wrapping the live Digital Saathi web app (`minSdk 24+`) |
| `assets/logo.png` | Official Digital Saathi logo |
| `assets/splash screen.png` | Application splash screen graphic |
| `assets/DIGITAL SAATHI APP.png` | QR code linking to the Android APK download |
| `assets/poster.jpg` | Awareness & promotional poster with the app download QR code |
| `survey/` | Community Engagement Project (CEP) survey responses (`CSV` and `PDF`) |

## Key Features

- **Bilingual Interface (`मराठी` / `हिंदी`):** Language selection screen and instant top-bar toggle persisted in `localStorage`.
- **7 Topic Categories & 17 Step-by-Step Guides:**
  - **Digital Payments (`डिजिटल पेमेंट`):** UPI payments, QR code scanning, checking bank balance
  - **Cyber Safety (`सायबर सुरक्षा`):** Recognizing OTP scams, spotting fake messages, creating strong passwords
  - **Government Schemes (`सरकारी योजना`):** PM Kisan, Ayushman Bharat, online Ration Card services
  - **Mobile Usage (`मोबाईल वापर`):** Using WhatsApp, camera & photos
  - **Online Learning (`ऑनलाईन शिक्षण`):** Learning via YouTube and the DIKSHA app
  - **Jobs & Skills (`नोकरी व कौशल्य`):** Online job search and Skill India training
  - **Agriculture Info (`शेती माहिती`):** Weather forecasts and mandi/market prices
- **AI Saathi (`AI साथी`):** Interactive assistant with voice input (`mr-IN` / `hi-IN` via Web Speech API), offline fallback guidance, and direct links to ChatGPT, Gemini, and Perplexity.
- **Emergency Helplines (`आपत्कालीन सेवा`):** Quick-dial cards for Police (`100`), Ambulance (`102`), Fire (`101`), Women Helpline (`1091`), and Cyber Fraud Helpline (`1930`).
- **Search, Bookmarks & Sharing:** Keyword and voice search, saved category bookmarks (`localStorage`), guide feedback, and WhatsApp sharing.

## Running Locally

- **Web App:** Open `digital-saathi.html` directly in any modern desktop or mobile browser.
- **Android:** Install `digital saathi.apk` on an Android device (Android 7.0 / API 24 or higher).
