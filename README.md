
# QR Code Generator - Frontend

## Overview
QR Code Generator is a secure and modern web application built with the MERN Stack. It allows instructors to generate time-limited QR codes for students to scan and register attendance. The system includes GPS location validation, browser fingerprinting to prevent duplicate check-ins, and a dashboard to monitor registered students with Excel export functionality.

## Features

- **QR Code Generation**: Create unique QR codes for each lecture
- **GPS Location Verification**: Verifies that the student is physically close to the instructor before allowing check-in
- **Browser Fingerprint Detection**: Prevents students from scanning multiple times using the same device
- **QR Expiration Timer**: Auto-expiry of QR codes after a defined period
- **Instructor Dashboard**: View attendance records in real-time
- **Export to Excel**: Export attendance data to `.xlsx` format
- **Responsive UI**: Fully responsive across mobile, tablet, and desktop

## Technologies Used

### Frontend

- **React 19**: Modern JavaScript library for building user interfaces
- **React Router 7**: Navigation and routing
- **Tailwind CSS 4**: Utility-first CSS framework for fast UI development
- **Material Tailwind**: UI components built on Tailwind
- **Flowbite**: Prebuilt Tailwind components
- **Lucide React**: Icon library
- **Axios**: Promise-based HTTP client for API requests
- **React Geolocated**: Access user's real-time location via browser
- **FingerprintJS**: Browser fingerprinting for user/device identification
- **Context API**: State management

### Development Tools

- **Vite 6**: Fast frontend build tool for modern apps
- **ESLint 9**: Code linting and quality control
- **@vitejs/plugin-react**: React plugin for Vite
- **npm**: JavaScript package manager

### Backend

- **Node.js + Express**
- **MongoDB**
- **JWT Authentication**
- **Token stored in localStorage**
- **Custom-built REST APIs**

> Backend Repository: [QR-Code-Generator-Backend-Nodejs](https://github.com/shrookkhaled2003/QR-Code-Generator-Backend-Nodejs.git)

### Deployment

- Frontend hosted on Netlify  
🔗 [https://qrattendancefy.netlify.app/](https://qrattendancefy.netlify.app/)

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm (v7 or higher)

### Installation

1. Clone the repository
```bash
git clone https://github.com/shrookkhaled2003/QR-Code-Generator-Frontend-React.git
cd Qr-Code-Generator-Frontend-React
```

2. Install dependencies
```bash
npm install
```

3. Run the development server
```bash
npm run dev
```

4. Open your browser at `http://localhost:5173`

### Building for Production

```bash
npm run build
```

The production-ready files will be generated in the `dist/` folder.

## Project Structure

```
├── public/                  # Static assets
├── src/
│   ├── api/                # API call services
│   ├── assets/             # Images and media
│   ├── components/         # Reusable UI components
│   │   ├── attendance/
│   │   ├── getAttendance/
│   │   ├── lectureForm/
│   │   ├── navbar/
│   │   ├── qr-history/
│   │   └── qrcode/
│   ├── context/            # React Context API
│   ├── hooks/              # Custom React hooks
│   ├── pages/              # Main pages
│   ├── App.jsx             # Root component
│   ├── main.jsx            # Entry point
│   ├── App.css / index.css # Styling
├── index.html              # HTML template
├── vite.config.js          # Vite config
├── .gitignore              # Git ignored files
├── eslint.config.js        # ESLint config
├── package.json            # Dependencies and scripts
```

## Future Improvements

- Enhanced GPS spoofing detection
- Multi-factor verification methods for increased security
- Student-side confirmation messages and error handling
- Admin-level control panel for full attendance logs

## License

MIT

## Acknowledgements

- [React](https://react.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Vite](https://vitejs.dev/)
- [FingerprintJS](https://fingerprint.com/)
- [Flowbite](https://flowbite.com/)
- [Material Tailwind](https://www.material-tailwind.com/)
- [Netlify](https://netlify.com)
