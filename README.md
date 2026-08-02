# 🏥 Medical & Hospital Management System (HMS)

> **A comprehensive Flutter application built with Clean Architecture, MVC pattern, GetX state management, Firebase Services, and RESTful APIs for modern healthcare management and appointment scheduling.**

---

## 📸 App Screenshots

| Patient Home | Doctor Booking | Hospital Details | Medical Record |
| :---: | :---: | :---: | :---: |
| <img src="assets/screenshots/patient_home.png" width="220"/> | <img src="assets/screenshots/doctor_booking.png" width="220"/> | <img src="assets/screenshots/hospital_details.png" width="220"/> | <img src="assets/screenshots/medical_record.png" width="220"/> |

| Doctor Schedule | Patient CV | Admin Dashboard | Input Doctor |
| :---: | :---: | :---: | :---: |
| <img src="assets/screenshots/doctor_schedule.png" width="220"/> | <img src="assets/screenshots/patient_cv.png" width="220"/> | <img src="assets/screenshots/admin_dashboard.png" width="220"/> | <img src="assets/screenshots/input_doctor.png" width="220"/> |

---

## 🌟 Overview & Key Features

The **Medical & Hospital Management System** is a robust cross-platform mobile application designed to seamlessly connect **Patients**, **Doctors**, and **Super Admins** within healthcare environments (supporting both government and private hospital sectors). 

### 👥 1. Patient Interface
* **Smart Dashboard:** Displays upcoming and past medical appointments with quick-access cards.
* **Appointment Booking Engine:** 
  * Select hospital type (Governmental vs. Private).
  * Filter by region/city (e.g., Muscat), hospital branch (e.g., Khoula Hospital), and clinical specialty.
  * Real-time slot selection powered by interactive duration bars.
* **Medical Profile & History:** Input personal health metrics, past surgeries/operations, and active health conditions.
* **Interactive Hospital & Doctor Directory:** Explore hospital profiles, geolocation maps, emergency hotlines, and attending doctors' schedules.

### 🩺 2. Doctor Interface
* **Daily Schedule Overview:** Real-time stream of scheduled patient consultations sorted by time and clinic specialty.
* **Comprehensive Patient Record (Patient CV):** Access full patient background including:
  * Personal demographics (Age, Gender, Contact).
  * Medical history & previous surgeries.
  * Patient self-reported symptoms & notes.
  * Historical visit logs and follow-up notes.

### 🛠️ 3. Super Admin Panel
* **Data Input & System Management:** Central control hub for onboarding medical personnel and healthcare facilities.
* **Hospital Onboarding (Hospital Form):** Manage hospital ID, directorship details, postal codes, emergency call numbers, and spatial location data.
* **Doctor Management (Input Doctor & Doctor CV):** Add doctor credentials, upload profile images, set specialties, and attach certificates.
* **Staff & User Role Assignment:** Provision new user credentials and delegate system roles (`Doctor`, `Receptionist`, `Admin`).
* **Advanced Schedule Planner (Jadwal):** Configure doctor shifts, dynamic time slots, and availability exceptions.

---

## 🏗️ System Architecture & Tech Stack

This project strictly adheres to **Clean Architecture** principles decoupled with the **MVC (Model-View-Controller)** pattern for scalable, testable, and maintainable enterprise software delivery.

```
       ┌──────────────────────────────────────────────────┐
       │                   VIEWS (UI)                     │
       │  GetView / GetWidget (Pages, Widgets, Dialogs)    │
       └─────────────────────────┬────────────────────────┘
                                 │ Reacts to State
                                 ▼
       ┌──────────────────────────────────────────────────┐
       │               CONTROLLERS (Logic)                │
       │  GetxController (State, Business Logic, Binding) │
       └───────────┬──────────────────────────┬───────────┘
                   │                          │
   API Calls / JSON│                          │ Firestore SDK / Auth
                   ▼                          ▼
  ┌──────────────────────────┐    ┌──────────────────────────┐
  │      REST API Client     │    │    Firebase Services     │
  │ (Dio / Http Services)    │    │ (Auth, Firestore, Storage)│
  └────────────┬─────────────┘    └────────────┬─────────────┘
               │                               │
               └───────────────┬───────────────┘
                               ▼
       ┌──────────────────────────────────────────────────┐
       │                   MODELS                         │
       │     Data Transfer Objects & Entities (JSON)      │
       └──────────────────────────────────────────────────┘
```

### 🛠️ Core Technologies:
* **Framework:** [Flutter](https://flutter.dev/) (Dart 3.x)
* **Architecture:** MVC Pattern with Clean Architecture principles.
* **State Management & Dependency Injection:** [GetX](https://pub.dev/packages/get) (Routes, State, Bindings, and Snackbars).
* **Backend Services:**
  * **Firebase Authentication:** Secure email/password login and user authorization roles.
  * **Cloud Firestore:** Real-time database for syncs across Patients, Doctors, and Admin feeds.
  * **Firebase Storage:** High-performance media hosting for doctor CVs, profile pictures, and hospital documents.
* **REST APIs:** Integrated HTTP/Dio client for external data synchronization and server interactions.

---

## 📂 Project Directory Structure

```text
lib/
├── app/
│   ├── data/
│   │   ├── models/                # Data Transfer Objects (DTOs) & Models
│   │   │   ├── user_model.dart
│   │   │   ├── doctor_model.dart
│   │   │   ├── hospital_model.dart
│   │   │   └── appointment_model.dart
│   │   ├── providers/             # REST API Services & Firestore Providers
│   │   │   ├── api_provider.dart
│   │   │   └── firebase_provider.dart
│   │   └── repositories/          # Data Layer Interfaces & Repositories
│   ├── modules/                   # MVC Feature Modules
│   │   ├── auth/                  # Authentication Module (Login / Register)
│   │   │   ├── controllers/
│   │   │   ├── views/
│   │   │   └── bindings/
│   │   ├── patient/               # Patient Feature Set
│   │   │   ├── home/
│   │   │   ├── booking/
│   │   │   ├── medical_record/
│   │   │   └── hospital_details/
│   │   ├── doctor/                # Doctor Feature Set
│   │   │   ├── schedule/
│   │   │   └── patient_profile/
│   │   └── admin/                 # Super Admin Control Center
│   │       ├── dashboard/
│   │       ├── input_doctor/
│   │       ├── hospital_form/
│   │       └── user_management/
│   ├── routes/                    # GetX Named Routes Configuration
│   │   ├── app_pages.dart
│   │   └── app_routes.dart
│   └── utils/                     # Global Constants, Theme, & Validators
│       ├── constants/
│       ├── helpers/
│       └── theme/
└── main.dart                      # Application Entrypoint & Initialization
```

---

## 🚀 Getting Started

Follow these step-by-step instructions to clone, set up, and run the project locally.

### 📋 Prerequisites

Ensure you have the following installed on your developer workstation:
* [Flutter SDK](https://docs.flutter.dev/get-started/install) (`>= 3.0.0`)
* [Dart SDK](https://dart.dev/get-dart) (`>= 3.0.0`)
* [Android Studio](https://developer.android.com/studio) or [VS Code](https://code.visualstudio.com/)
* A configured Firebase project.

### ⚙️ Installation & Setup

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/your-username/medical-hospital-management-system.git
   cd medical-hospital-management-system
   ```

2. **Install Dependencies:**
   ```bash
   flutter pub get
   ```

3. **Firebase Configuration Setup:**
   * Create a new project on the [Firebase Console](https://console.firebase.google.com/).
   * Register your Android and iOS applications inside Firebase.
   * Download `google-services.json` and place it in `android/app/`.
   * Download `GoogleService-Info.plist` and place it in `ios/Runner/`.
   * Alternatively, use the **FlutterFire CLI**:
     ```bash
     flutterfire configure
     ```

4. **REST API Base URL Configuration:**
   * Navigate to `lib/app/data/providers/api_provider.dart` and update the base URL string:
     ```dart
     static const String baseUrl = 'https://your-api-domain.com/api/v1';
     ```

5. **Run the Application:**
   ```bash
   flutter run
   ```

---

## 📱 Role-Based User Flow Overview

```text
               ┌──────────────────────────────┐
               │         Login Screen         │
               └──────────────┬───────────────┘
                              │ Authentication
                              ▼
            ┌───────────────────────────────────┐
            │     Role Guard / Router Check     │
            └───────┬───────────┬───────────┬───┘
                    │           │           │
      ┌─────────────┘           │           └─────────────┐
      ▼                         ▼                         ▼
┌──────────────┐        ┌──────────────┐        ┌──────────────────┐
│ Patient View │        │ Doctor View  │        │ Super Admin View │
├──────────────┤        ├──────────────┤        ├──────────────────┤
│ • Home       │        │ • Today      │        │ • Add Doctor     │
│ • Book Slot  │        │   Appointments│        │ • Add Hospital   │
│ • History    │        │ • View       │        │ • Manage Users   │
│ • Profile    │        │   Patient CV │        │ • Set Schedules  │
└──────────────┘        └──────────────┘        └──────────────────┘
```

---

## 📄 License

This project is released under the [MIT License](LICENSE). Feel free to modify and distribute as per license agreements.

---

## ✉️ Contact & Support

For queries, support, or bug reporting:
* **Author / Lead Developer:** Joseph Adel Adip
* **GitHub:** [@josephadel23400](https://github.com/josephadel23400)
* **Email:** josephadel020@gmail.com
