# MediSafe — Smart Medication Management App

An iOS-style mobile application for intelligent medication tracking, AI-powered pill verification, and family caregiver management. Built with React and Vite.

**Course:** HGD134 — Innovative and Creative Students  
**Student:** Aisha Farhana Zukrina Binti Azzady (2025698494)  
**Campus:** Kampus Jengka, Pahang, UiTM Malaysia

---

## ✨ Features

### 📱 Five Core Screens

**Today**
- Dose schedule with real-time status (Taken, Due, Upcoming, Missed)
- Visual progress ring showing daily adherence percentage
- "Take now" button for quick dose confirmation
- Time-based medication slots (Morning, Afternoon, Night)

**Reminder + AI Pill Verification**
- Camera viewfinder with pill detection
- Animated scanning effect with AI validation simulation
- Compartment confirmation before dose completion
- 2.2-second verification timer

**History**
- Weekly adherence bar chart (M–Su)
- Color-coded compliance levels (100%, 80%, 67%)
- Dose log with status badges (Taken, Missed)
- Historical timestamps and medication details

**Family (Caregiver View)**
- Monitor patient's medication status
- Receive alerts for missed doses
- Quick contact buttons (call/message)
- Recent activity timeline

**Add Medication**
- Medicine name and dosage input
- Time-of-day selection (Morning, Afternoon, Night)
- Compartment assignment (slots 1–7)
- Real-time form validation

---

## 🎨 Design Highlights

- **Color Palette:** Teal (`#119B95`), Deep Navy (`#0C2B2C`), Warm Amber (`#E8A23D`), Soft backgrounds
- **Typography:** System fonts (SF Pro Text / -apple-system)
- **iOS Aesthetic:** Rounded cards, subtle shadows, backdrop blur effects
- **Responsive:** Optimized for mobile-first design
- **Accessibility:** Clear status badges, icon indicators, high contrast

---

## 🛠️ Tech Stack

- **Framework:** React 18.3
- **Build Tool:** Vite 5.4
- **Styling:** CSS-in-JS (inline styles)
- **State Management:** React hooks (useState, useEffect)

---

## 📦 Project Structure

```
medisafe-app/
├── src/
│   ├── App.jsx           # Main app with all 5 screens
│   └── main.jsx          # React entry point
├── index.html            # HTML template
├── package.json          # Dependencies & scripts
├── vite.config.js        # Vite configuration
└── README.md             # This file
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v16+)
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/medisafe-app.git
cd medisafe-app

# Install dependencies
npm install
```

### Development

```bash
npm run dev
```

Opens at `http://localhost:5173`

### Build for Production

```bash
npm run build
```

Outputs to `dist/` folder

### Preview Build Locally

```bash
npm run preview
```

---

## 📝 Next Steps for Developers

This is a **starter template**. To make it production-ready:

1. **Replace Mock Data**
   - `INITIAL_DOSES` → Connect to ESP32 device or REST API
   - `WEEK` → Pull real adherence data from database
   - `HISTORY` → Query dose records from backend
   - `CARE_EVENTS` → Stream live caregiver notifications

2. **Wire AI Pill Verification**
   - Replace the 2.2-second timer with real camera integration
   - Connect to a model endpoint (TensorFlow.js or cloud API)
   - Validate pill against medication database

3. **Add Backend**
   - Set up Firebase, PostgreSQL, or custom REST API
   - User authentication & authorization
   - Real-time updates with WebSockets
   - Data persistence for doses & history

4. **Deploy as Native App**
   - Use **Expo** (React Native) for iOS/Android
   - Or use **Capacitor** to wrap the web app

5. **Add Features**
   - Push notifications for missed doses
   - Refill reminders based on inventory
   - Multi-language support
   - Dark mode toggle

---

## 🎓 Learning Notes

- All screens live in `src/App.jsx` for easy reference
- Modular components: `Icon`, `Badge`, `Card`, `Screen`, `Sheet`
- State managed with `useState` and `useEffect` hooks
- Icons drawn as inline SVG for performance
- Animations via CSS keyframes (`msScan`, `msPulse`, `msPop`)

---

## 📄 License

Open for educational use. HGD134 project submission.

---

## 💬 Questions?

For issues or feature suggestions, open an issue or contact the creator.

**Enjoy using MediSafe! Stay on track with your medications.** 💊✨
