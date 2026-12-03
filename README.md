<p align="center">
  <img src="https://github.com/dakshgopani/Health-Hub/blob/main/assets/logo/LOGO_HH_README.png" alt="HealthHub Logo" width="84" height="84" />
</p>
<h1 align="center">HealthHub</h1>

<p align="center">
  <strong>Your next step in care.</strong>
</p>

<p align="center">
  A unified AI-powered healthcare platform — explore symptoms, manage medical records, connect with doctors, and access essential healthcare tools in one place.
</p>

<p align="center">
  <a href="https://healthub-web.vercel.app">
    <img src="https://img.shields.io/badge/Live_Demo-Try_HealthHub-7C3AED?style=for-the-badge" alt="Live Demo" />
  </a>
  <a href="https://github.com/dakshgopani/Health-Hub/stargazers">
    <img src="https://img.shields.io/github/stars/dakshgopani/Health-Hub?style=for-the-badge&color=yellow" alt="GitHub Stars" />
  </a>
  <a href="https://github.com/dakshgopani/Health-Hub/commits/main">
    <img src="https://img.shields.io/github/last-commit/dakshgopani/Health-Hub?style=for-the-badge" alt="Last Commit" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-purple?style=for-the-badge" alt="MIT License" />
  </a>
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> •
  <a href="#features">Features</a> •
  <a href="#product-promo">Product Promo</a> •
  <a href="#app-screenshots">Screenshots</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#technology-stack">Tech Stack</a> •
  <a href="CONTRIBUTING.md">Contributing</a>
</p>

<p align="center">
  <strong><a href="https://healthub-web.vercel.app">Explore HealthHub</a> · <a href="https://youtu.be/y_9DbBk0twQ">Watch the product demo</a></strong>
</p>

---

## Why HealthHub?

A health question starts in a search tab. Your prescription is buried in a message. Your doctor's number is somewhere in your contacts.

**Healthcare shouldn't feel this fragmented.**

HealthHub brings symptom assessment, medical records, doctor discovery, telemedicine, medicine assistance, and emergency-service workflows together in a single application. The goal is simple: help people navigate their next step in care without switching between disconnected tools.

---

## Features

- **AI-Powered Symptom Assessment**: Explore possible conditions with an interactive symptom checker powered by Naive Bayes, SVM, and Random Forest models, with model confidence scores.
- **Medical Vault**: Manage medical records with IPFS integration and time-limited sharing codes for controlled doctor access.
- **MediBot — Health Assistant**: Ask health-related questions through a conversational assistant powered by Google Generative AI, with conversation history and health-topic restrictions.
- **Doctor Discovery & Telemedicine**: Browse doctors, book appointments, and explore video consultations through Agora RTC.
- **Medicine Scanner & Recommender**: Scan medicine labels or codes and explore AI-generated medication information and OTC suggestions.
- **Health Quizzes**: Build health awareness through interactive quizzes and a reward system.
- **Nearby Hospitals**: Discover healthcare facilities using GPS and OpenStreetMap.
- **Emergency & Community Tools**: Explore ambulance booking, blood donation requests, and donor rewards through integrated prototype workflows.

---

## Product Promo

<p align="center">
  <a href="https://www.youtube.com/watch?v=y_9DbBk0twQ">
    <img src="https://img.youtube.com/vi/y_9DbBk0twQ/hqdefault.jpg" alt="Watch the HealthHub product demo on YouTube" width="640" />
  </a>
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=y_9DbBk0twQ"><strong>▶ Watch the product demo on YouTube</strong></a>
</p>

---

## Quick Start

### Prerequisites

- Flutter SDK compatible with Dart 3.4.1 or higher
- Dart SDK 3.4.1 or higher
- A configured Firebase project
- Android Studio or VS Code with Flutter/Dart extensions
- A supported device, emulator, or browser

### Install & Run

```sh
git clone https://github.com/dakshgopani/Health-Hub.git
cd Health-Hub
flutter pub get
```

Configure Firebase and the required API integrations before running the app. See [Configuration](#configuration).

```sh
# Android
flutter run -d android

# Web
flutter run -d chrome

# iOS (requires macOS and Xcode)
flutter run -d ios

# Desktop (on the corresponding supported host OS)
flutter run -d windows
# or: flutter run -d macos / flutter run -d linux
```

Use `flutter devices` to find an available device ID if needed. Platform-specific features may require additional setup.

---

## App Screenshots

| Onboarding | Home dashboard |
| :---: | :---: |
| <img src="assets/screenshots/onboarding.png" alt="HealthHub onboarding screen" width="220" /> | <img src="assets/screenshots/home.png" alt="HealthHub home dashboard" width="220" /> |

| AI disease prediction | Prediction results |
| :---: | :---: |
| <img src="assets/screenshots/disease-prediction.png" alt="Disease prediction category selection" width="220" /> | <img src="assets/screenshots/prediction-result.png" alt="Disease prediction results" width="220" /> |

| Doctor finder | Medicine recommender |
| :---: | :---: |
| <img src="assets/screenshots/doctor-search.png" alt="Doctor finder screen" width="220" /> | <img src="assets/screenshots/medicine-recommender.png" alt="Medicine recommendation screen" width="220" /> |

| Health chatbot | Emergency services |
| :---: | :---: |
| <img src="assets/screenshots/health-chatbot.png" alt="Health chatbot screen" width="220" /> | <img src="assets/screenshots/emergency-services.png" alt="Emergency services screen" width="220" /> |

<details>
<summary><strong>View more screenshots</strong></summary>

| Medical history | Medicine scanner |
| :---: | :---: |
| <img src="assets/screenshots/medical-history.png" alt="Medical history screen" width="220" /> | <img src="assets/screenshots/medicine-scanner.png" alt="Medicine scanner screen" width="220" /> |

| Health quiz | Nearby hospitals |
| :---: | :---: |
| <img src="assets/screenshots/health-quiz.png" alt="Health quiz screen" width="220" /> | <img src="assets/screenshots/nearby-hospitals.png" alt="Nearby hospitals map" width="220" /> |

| Ambulance booking | Blood donation |
| :---: | :---: |
| <img src="assets/screenshots/ambulance-booking.png" alt="Ambulance booking screen" width="220" /> | <img src="assets/screenshots/blood-donation.png" alt="Blood donation screen" width="220" /> |

</details>

---

## Architecture

```mermaid
flowchart LR
    App["Mobile App<br/>Flutter + Dart"] --> Auth[Firebase Auth]
    Auth --> Firestore[(Firestore)]
    App --> Prediction["Symptom Prediction<br/>Naive Bayes · SVM · Random Forest"]
    Prediction -->|ML API| GenAI[Google Generative AI]
    App --> Chatbot["MediBot<br/>Gemini 1.5 Flash"]
    Chatbot --> GenAI
    App --> Scanner["Medicine Scanner<br/>MobileScanner · QR Code"]
    Scanner -->|Images| Storage[(Firebase Storage)]
    Firestore --> Storage
    App --> Telemed[Video Consultation]
    Telemed --> Agora[Agora RTC]
    App --> Emergency[Emergency Services]
    Emergency --> MapAPI[OpenStreetMap]
    Emergency --> Ambulance[Ambulance Booking System]

    classDef app fill:#1e293b,stroke:#a78bfa,color:#ffffff
    classDef cloud fill:#0f172a,stroke:#818cf8,color:#ffffff
    classDef external fill:#172554,stroke:#60a5fa,color:#ffffff
    class App,Auth app
    class Firestore,Storage,Prediction,Chatbot,Scanner,Telemed,Emergency cloud
    class GenAI,Agora,MapAPI,Ambulance external
```

---

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Mobile Framework | Flutter |
| Language | Dart 3.4.1+ |
| State Management | Provider |
| UI Components | Cupertino Icons, Font Awesome 5, Curved Navigation Bar |
| Authentication & Cloud Backend | Firebase Auth, Firestore, Firebase Storage |
| AI & Machine Learning | TensorFlow, Naive Bayes, SVM, Random Forest, Google Generative AI |
| Telemedicine | Agora RTC Engine |
| Maps & Location | OpenStreetMap, flutter_map, GPS |
| Notifications & Background Tasks | Local/push notifications, Workmanager |
| Media Processing | Mobile Scanner, QR code packages |
| Medical Records & Data Storage | Firestore, IPFS |
| Cryptography | AES encryption, SHA-256 hashing |

---

## Project Structure

```text
lib/
├── api/                         # API integrations
├── models/                      # Doctors, predictions, symptoms
├── screens/
│   ├── auth/                    # Login, signup, onboarding
│   ├── home/                    # Main dashboard
│   ├── emergency_services/
│   ├── doctor_appointment_booking/
│   ├── medical_history/
│   ├── medicine/
│   ├── blood_donation/
│   └── chatbot.dart             # Chat interface
├── services/                    # Business logic and integrations
├── widgets/                     # Reusable UI components
├── theme/                       # Colors and typography
├── firebase_options.dart
└── main.dart

assets/
├── csv/                         # Doctor data
├── json/                        # Health tips, medicine data, quizzes
├── images/                      # UI assets
├── icons/                       # App icons
├── fonts/                       # Custom fonts
├── logo/                        # App logo
└── screenshots/                 # Product screenshots

test/
└── widget_test.dart
```

---

## Configuration

### Firebase

Configure authentication, Firestore, and Firebase Storage using your own Firebase project. Generate or update `lib/firebase_options.dart` and configure the required platform files, including:

- `android/app/google-services.json`
- iOS Firebase configuration in `ios/Runner/`

### Google Generative AI & Agora

The Gemini integration is located in `lib/screens/chatbot.dart`. Configure the required Gemini and Agora credentials for your environment. Do not commit secret API keys or embed long-lived secrets in client applications. For production, route privileged API requests through a secured backend and issue Agora tokens server-side.

---

## Running Tests

```sh
flutter test

# Run with coverage
flutter test --coverage
```

---

## Build & Release

```sh
# Android APK
flutter build apk --release

# Android App Bundle
flutter build appbundle --release

# iOS (macOS and Xcode required)
flutter build ios --release

# Web
flutter build web
```

---

## Privacy & Medical Disclaimer

HealthHub explores medical-record protection using encryption, integrity hashing, and time-limited access controls. SHA-256 is a hashing algorithm, not encryption. Do not upload real sensitive medical data to an unverified demo environment.

HealthHub is a healthcare technology project, not a clinically validated diagnostic system. AI-generated assessments, confidence scores, and medication suggestions are informational and do not replace professional medical advice. Emergency features shown in the demo are prototype workflows and should not be relied on in an actual emergency.

---

## Contributing

Contributions, feedback, and suggestions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines, or open an [issue](https://github.com/dakshgopani/Health-Hub/issues) to report a bug or suggest an improvement.

---

## Team

- [Daksh Gopani](https://github.com/dakshgopani)
- [Rudra Parmar](https://github.com/rudraparmar76)
- [Vinit Shah](https://github.com/Vinit062006)

---

## License

[MIT](LICENSE)

<p align="center">
  <strong>HealthHub — Your next step in care.</strong>
</p>
