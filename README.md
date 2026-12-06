# 🛡️ VisionGuard AI

**AI-Powered Security Camera System with Real-Time Human Detection**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF?logo=yolo&logoColor=black)
![GUI](https://img.shields.io/badge/GUI-CustomTkinter-1f6fff)
![Encryption](https://img.shields.io/badge/Security-AES--256%20%2B%20LZMA-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

VisionGuard AI is a desktop security application that goes beyond simple motion detection. Built with **YOLOv8** neural networks, it recognises actual humans — ignoring shadows, lighting changes, and background noise — and alerts you instantly when a restricted zone is breached.

---

## ✨ Features

- **YOLOv8 Human Detection** — Detects people with confidence scoring (`class 0`, ≥ 45% confidence), not just pixel motion.
- **Multi-Person Tracking** — Centroid tracker assigns unique, persistent IDs to each person across frames.
- **Real-Time Heatmap** — Visualises movement density with time-decay fading.
- **Restricted Zone System** — Draw custom zones on the camera feed; any breach triggers an instant alert.
- **Night Vision (CLAHE)** — Adaptive contrast enhancement in LAB colour space for low-light environments.
- **AES-256 Encryption** — All captured snapshots are LZMA-compressed and AES-256 CBC encrypted before storage.
- **Persistent Notifications** — Every alert is saved to local SQLite with timestamp and detection reference.
- **Telegram Alerts** — Sends instant photo and message notifications to your Telegram on zone breach.
- **Dark & Light Theme** — Full theme switching from the Settings page.
- **User Accounts** — Register, log in, update credentials, and manage your account locally.

---

## 📸 Screenshots

### Real-Time Human Detection & Restricted Zone Breach (YOLOv8)

| Dashboard (Active Detection) | Live Feed (Active Detection) |
| :---: | :---: |
| ![Dashboard Human Detection](screenshots/09_dashboard_detection.png) | ![Live Feed Human Detection](screenshots/10_live_detection.png) |

### Authentication

| Login | Sign Up |
| :---: | :---: |
| ![Login Page](screenshots/01_login.png) | ![Sign Up Page](screenshots/02_signup.png) |

### Monitoring & Records

| Dashboard | Live Camera |
| :---: | :---: |
| ![Dashboard Page](screenshots/03_dashboard.png) | ![Live Camera Page](screenshots/04_live.png) |

| Records | Notifications |
| :---: | :---: |
| ![Records Page](screenshots/05_records.png) | ![Notifications Page](screenshots/06_notifications.png) |

### Settings & About

| Settings & Logs | About |
| :---: | :---: |
| ![Settings Page](screenshots/07_settings.png) | ![About Page](screenshots/08_about.png) |

---

## 📁 Project Structure

```text
VısualGuardAI_3/
├── main.py                         # Application entry point
├── requirements.txt                # Python dependencies
├── .env                            # Telegram credentials (not committed)
├── backend/
│   ├── camera.py                   # Camera loop, YOLOv8, centroid tracker, heatmap, zones
│   ├── database.py                 # SQLite manager for users, detections, notifications
│   ├── encryption.py               # AES-256 CBC encryption & LZMA compression
│   ├── notifier.py                 # Telegram Bot API integration
│   └── log_manager.py              # System event logging
├── config/
│   └── settings.py                 # Colours, theme, and global layout configuration
├── gui/
│   ├── login/
│   │   ├── login_page.py           # Login & register container
│   │   ├── login_tab.py            # Login form
│   │   └── signin_tab.py           # Registration form
│   ├── dashboard/
│   │   ├── dashboard_page.py       # Main dashboard with sidebar & all pages
│   │   ├── settings_page.py        # Settings container
│   │   └── settings_tab.py         # Account, Telegram & appearance settings
│   └── shared/
│       ├── components.py           # Reusable UI components
│       ├── logs_viewer.py          # System logs viewer widget
│       └── message_box.py          # Custom modal dialogs
└── logs/                           # Auto-generated encrypted & JSON log files
```

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/esilacodes/VisionGuardAIproject.git
cd VisionGuardAIproject/VısualGuardAI_3
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

- **Windows:**
  ```bash
  venv\Scripts\activate
  ```
- **macOS / Linux:**
  ```bash
  source venv/bin/activate
  ```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

> **Note:** On the first run, YOLOv8 automatically downloads the `yolov8n.pt` model weights (~6 MB). An internet connection is only required for the first launch.

### 4. Set up Telegram Alerts *(optional)*

Create a `.env` file in the project root:

```env
TELEGRAM_BOT_TOKEN=your_bot_token_here
TELEGRAM_CHAT_ID=your_chat_id_here
```

To obtain these values:
1. Open Telegram and search for `@BotFather`, send `/newbot`, and follow the prompts to get your bot token.
2. Send any message to your bot, then visit `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates` to find your `chat_id`.

### 5. Run the application

```bash
python main.py
```

---

## 🧭 How to Use

1. **Starting Detection:** Launch the app, create an account or log in, go to **Dashboard** or **Live**, and click **Start**.
2. **Drawing a Restricted Zone:** While the camera is running, click **Draw Zone** in the control panel, then click and drag on the Live Feed to define a rectangle. Anyone entering that area triggers a **Zone Breach** alert and sends a Telegram photo notification.
3. **Overlays:**
   - **Heatmap:** Visualises movement density (red = high traffic, blue = low traffic).
   - **Trajectories:** Draws movement paths for each tracked person.
   - **Night Vision:** Applies CLAHE enhancement in low-light environments.
4. **Settings:** Update your username/password, configure or test your Telegram connection, and switch between **Dark** and **Light** themes.

---

## 📄 Pages Overview

| Page | Description |
| :--- | :--- |
| **Dashboard** | Camera feed with control panel, sensitivity slider, and live statistics |
| **Live** | Full-screen camera view with sensitivity controls |
| **Records** | Saved detections with decrypted snapshot viewer |
| **Notifications** | Alert history with timestamps and snapshot previews |
| **Logs** | System event, motion detection, and notification log viewer |
| **Settings** | Account management, Telegram setup, and theme switching |
| **About** | Feature overview, usage guide, and technology stack |

---

## 🧠 How the AI Works

1. Each camera frame is passed to the **YOLOv8n** neural network, which detects persons (`class 0` from COCO). Detections below **45% confidence** are filtered out to minimise false alarms.
2. Confirmed detections are sent to the **centroid tracker**, which computes each bounding box's centre point and matches it to the nearest centre from the previous frame using Euclidean distance, assigning a stable ID across frames.
3. Each tracked person's centre point is checked against defined **restricted zones**; entering a zone triggers a breach event.
4. Simultaneously, a **heatmap accumulator** updates the density map in the bounding box region and applies a per-frame decay factor so older movements fade naturally.
5. On breach confirmation, the system compresses and encrypts the snapshot with **AES-256 CBC**, stores it in SQLite, logs the notification, and dispatches a photo alert via Telegram.

---

## 🔒 Security & Privacy

- **AES-256 CBC Encryption:** All detection snapshots are encrypted before being written to the database, using a unique initialisation vector (IV) for every operation.
- **LZMA Compression:** Images are compressed prior to encryption to reduce storage footprint.
- **100% Local Storage:** The SQLite database lives locally on your machine — no cloud storage, no external servers.
- **Credential Safety:** Telegram tokens are loaded from `.env` and excluded from version control.

---

## 🛠️ Requirements & Technologies Used

| Component | Purpose | Minimum Version |
| :--- | :--- | :--- |
| **Python** | Core language | `3.10+` |
| **CustomTkinter** | Modern desktop GUI framework | `5.2.0+` |
| **Ultralytics (YOLOv8)** | Real-time human detection neural network | `8.0.0+` |
| **OpenCV** | Camera capture, image processing, CLAHE night vision | `4.8.0+` |
| **NumPy** | Heatmap density accumulation | `1.24.0+` |
| **Pillow** | Image conversion between OpenCV and Tkinter | `10.0.0+` |
| **cryptography** | AES-256 CBC encryption | `41.0.0+` |
| **SQLite3** | Local database for users, detections, and notifications | Built-in |
| **LZMA** | Image compression before encryption | Built-in |
| **requests** | Telegram Bot API communication | `2.31.0+` |
| **python-dotenv** | Secure credential loading from `.env` | `1.0.0+` |

---

## 📜 License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.

## 👥 Authors

Developed as an AI-assisted capstone project demonstrating real-time computer vision, secure local storage, and modern desktop GUI development with Python.

> *"Classical security systems detect motion. VisionGuard AI detects people."*
