# Farm Irrigation Guide - React App

A comprehensive crop water stress simulator and farm irrigation system built with React.

## Features

✨ **Key Features:**
- 🌙 **Dark/Light Mode Toggle** - Switch between dark and light themes with persistent storage
- 🌐 **Multi-Language Support** - English, Spanish, French, and Hindi
- 👤 **User Credentials** - Email and password login system with persistent user data
- 🌾 **Crop Selection** - 8 different crop types with specific water requirements
- 🧪 **Advanced Simulation** - Real-time water stress and irrigation scheduling
- 📊 **Interactive Charts** - Plotly visualizations for water budget and stress analysis
- 📥 **CSV Export** - Download irrigation plans as CSV files
- 📱 **Responsive Design** - Works perfectly on desktop and mobile devices

## Installation

1. Navigate to the project directory:
```bash
cd "c:\Users\hp\OneDrive\Desktop\SELF PROJECT"
```

2. Install dependencies:
```bash
npm install
```

## Running the App

Start the development server:
```bash
npm start
```

The app will open at `http://localhost:3000`

## Building for Production

```bash
npm build
```

This creates an optimized production build in the `build` folder.

## Usage

1. **Log In**: Enter your email and password to access the analysis features
2. **Select Language**: Choose your preferred language from the dropdown
3. **Configure Settings**:
   - Select your crop type
   - Choose your soil profile
   - Enter current soil moisture
   - Set weather expectations
   - Define planning horizon (days)
4. **Analyze**: Click "ANALYZE MY FIELD" to generate irrigation schedule
5. **Review Results**: Check the irrigation timeline, charts, and detailed table
6. **Download**: Export your irrigation plan as a CSV file

## Dark Mode

- Toggle between dark and light modes using the moon/sun icon in the header
- Your preference is automatically saved

## Supported Languages

- 🇬🇧 English
- 🇪🇸 Spanish (Español)
- 🇫🇷 French (Français)
- 🇮🇳 Hindi (हिंदी)

## Technical Stack

- **React 18** - UI Framework
- **Plotly.js** - Interactive charts
- **CSS3** - Styling and animations
- **LocalStorage** - User preferences and login persistence

## Browser Support

- Chrome/Chromium
- Firefox
- Safari
- Edge

## License

Free to use and modify.
