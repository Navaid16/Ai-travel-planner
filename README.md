# 🌍 WanderAI — AI-Powered Smart Travel Planner & Booking Portal

**Plan smarter, budget accurately, and book seamlessly with Generative AI.**

---

## 📖 Overview

**WanderAI** is an end-to-end, full-stack smart travel planning and commercial booking web portal designed specifically for Indian travelers. Unlike traditional travel sites that require separate tabs for itinerary ideas, budget calculators, hotel tariffs, train/flight searches, and weather checks, WanderAI unifies the entire workflow into a single intelligent interface.

Users simply enter their **origin, destination, travel dates, group size, companion type, primary interest, and comfort tier** (Budget, Balanced, or Luxury)—without needing a pre-calculated budget—and WanderAI synthesizes a complete, mathematically verified travel blueprint in seconds.

---

## 📸 Application Showcase

### 1. Destination Discovery & Smart Trip Planner
| Popular Indian Destinations | Zero-Friction AI Trip Builder |
| :---: | :---: |
| ![Popular Destinations](screenshots/destinations.png) | ![Trip Planner Form](screenshots/trip_planner_form.png) |
| *Curated destination gallery (Manali, Goa, Jaipur, Rishikesh, Agra, Srinagar)* | *Intuitive trip parameter form—no prior budget input required* |

### 2. Verified INR Budget Breakdown & Day-by-Day Itinerary
| Automated INR Cost Estimation & Package Checkout | Visual Budget Split (Chart.js) & Daily Schedule |
| :---: | :---: |
| ![Estimated Trip Budget](screenshots/estimated_budget.png) | ![Chart and Itinerary](screenshots/chart_itinerary.png) |
| *Category-wise INR breakdown with one-click package booking* | *Interactive Chart.js doughnut chart & structured daily plan* |

### 3. Hotels, Transport Booking & Smart Packing Checklist
| Categorized Stays & Day-Wise Exploration | IRCTC Trains, Flights & Interactive Packing List |
| :---: | :---: |
| ![Recommended Hotels](screenshots/hotels_itinerary.png) | ![Transport and Packing](screenshots/transport_packing.png) |
| *Budget, Balanced & Luxury stays with Maps & instant booking* | *Live train/flight/bus search, ticket booking & packing checklist* |

### 4. Live Weather Forecast, PDF Export & Floating Help AI Chatbot
| Open-Meteo Live Weather & A4 PDF Download | Real-Time Floating `Help AI` Assistant |
| :---: | :---: |
| ![Weather and PDF Export](screenshots/weather_pdf.png) | ![Help AI Chatbot](screenshots/help_ai_chatbot.png) |
| *Real-time temperature, rain advisories & one-click PDF export* | *Conversational Gemini AI travel assistant for instant answers* |

---

## ✨ Key Features

* 🤖 **Structured Generative AI Itinerary:** Powered by **Google Gemini 2.5 Flash** using strict JSON schema enforcement to generate day-by-day sightseeing schedules tailored to group dynamics and interests.
* 💰 **Deterministic INR Budget Reconciliation:** Server-side Python validation sanitizes AI numbers, reconciles 5 expense categories (*Accommodation, Transport, Food, Activities, Miscellaneous*), and computes exact group and per-person costs in Indian Rupees (`₹`).
* 📊 **Interactive Financial Analytics:** Visualizes category-wise budget splits dynamically using **Chart.js** doughnut charts alongside itemized expense tables.
* 🌦️ **Live Weather & Travel Advisories:** Integrates **Open-Meteo** geocoding and forecast APIs to display real-time temperature, humidity, wind speed, multi-day forecasts, and automated rain/thunderstorm alerts.
* 🚄 **MakeMyTrip-Inspired Quick Transit & Stay Booking:** Features instant deep-link search for **IRCTC Trains**, **Google Flights**, and **Hotels**, plus categorized stay recommendations with **Google Maps** links.
* 💳 **Simulated Payment Checkout & Confirmation:** Interactive checkout modal supporting **UPI (GPay/PhonePe/Paytm), Credit/Debit Cards, and Net Banking**, generating unique booking reference IDs (`WAI-...`).
* 🔐 **User Authentication & Automated Travel History (`My Trips`):** Secure registration and login using **Werkzeug** password hashing with **SQLite** persistence so users can reload, track, or delete past trips anytime.
* 💬 **Floating `Help AI` Travel Chatbot:** Real-time conversational assistant in the bottom-right corner answering destination, seasonal, food, and budget queries.
* 📄 **One-Click A4 PDF Export:** Client-side **jsPDF** integration compiles the entire itinerary, budget table, hotels, and packing checklist into a clean downloadable A4 report.

---

## 🛠️ Tech Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Frontend** | HTML5, CSS3 (Grid/Flexbox), Vanilla JavaScript (ES6+), Chart.js, jsPDF |
| **Backend** | Python 3.11+, Flask 3.x, Gunicorn WSGI |
| **AI & External APIs** | Google GenAI SDK (`gemini-2.5-flash`), Open-Meteo Weather & Geocoding APIs |
| **Database & Auth** | SQLite 3 (`wanderai.db`), Werkzeug Security (`PBKDF2` Hashing), Flask Sessions |
| **Deployment** | GitHub, Render Cloud |

---

## 🏗️ System Architecture

```text
[Client Browser: HTML5 / CSS3 / JS / Chart.js / jsPDF]
       │
       ▼  (Asynchronous REST JSON via Fetch API)
[Flask Backend (app.py): Input Validation + Gemini 2.5 Flash + Budget Sanitizer]
       │                                      │
       ▼                                      ▼
[SQLite Database (wanderai.db)]        [External Cloud APIs]
 ├── users (Auth & Profiles)            ├── Google Gemini 2.5 Flash
 ├── trips (JSON Plans & Bookings)      ├── Open-Meteo Weather API
 └── contacts (Support Inquiries)       └── Google Maps / IRCTC / Flights
```

---

## 📂 Project Structure

```text
AI-travel-planner/
├── app.py                  # Flask backend, REST APIs, Gemini AI & SQLite logic
├── requirements.txt        # Production Python dependencies
├── .env                    # Environment variables (GEMINI_API_KEY, SECRET_KEY)
├── wanderai.db             # Auto-initialized SQLite database
├── screenshots/            # Application UI screenshots for README showcase
├── templates/
│   └── index.html          # Main single-page responsive UI & modals
└── static/
    ├── style.css           # Custom styling, responsive grids & chat widget UI
    └── script.js           # Client-side state, Chart.js, Open-Meteo & jsPDF logic
```

---

## 🚀 Local Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Navaid16/AI-travel-planner.git
   cd AI-travel-planner
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   Create a `.env` file in the root directory and add your Google AI Studio key:
   ```env
   GEMINI_API_KEY=your_google_gemini_api_key_here
   SECRET_KEY=your_flask_secret_key_here
   ```

5. **Run the application:**
   ```bash
   python app.py
   ```
   Open `http://127.0.0.1:5000` in your browser.

---

## 🔮 Future Enhancements

* Integration with live travel inventory APIs (Amadeus / IRCTC B2B) for real-time seat availability.
* Migration from SQLite to managed PostgreSQL (Supabase) for persistent cloud storage across redeploys.
* Razorpay payment gateway integration with automated email/SMS ticket receipts.
* Interactive multi-stop route plotting using Leaflet.js / Google Maps JavaScript API.


