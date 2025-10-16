# AR Sculpture Experience

A location-based augmented reality installation that creates interactive experiences around physical sculptures. Users can discover, interact with, and leave digital marks on sculptures through their mobile devices.

## 🎨 Features

- **GPS Location Unlocking**: Experience unlocks only when within 10 meters of the sculpture
- **AR Marker Detection**: Camera-based AR tracking using AR.js
- **User Interactions**: Upload photos/videos or send messages
- **Cloud Storage**: Firebase integration for persistent content
- **Physical Feedback**: Optional Raspberry Pi LED activation (Phase 2)

## 🚀 Quick Start

### Local Development

1. Clone the repository:
```bash
git clone https://github.com/yourusername/ar-sculpture-experience.git
cd ar-sculpture-experience
```

2. Start local server:
```bash
npm run dev
```

3. Open on your phone:
```
http://[your-computer-ip]:8000
```

### Testing Mode

To bypass GPS for indoor testing, uncomment lines 306-311 in `index.html`:

```javascript
// FOR TESTING: Bypass GPS (uncomment these lines)
window.addEventListener('load', () => {
    document.getElementById('gps-status').innerHTML = '<p>🧪 TEST MODE</p>';
    document.getElementById('start-ar-btn').style.display = 'block';
    isNearSculpture = true;
});
```

## 📱 Deployment

### Deploy to Vercel

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Deploy:
```bash
vercel
```

3. Follow the prompts to connect to your Vercel account

### Deploy via GitHub

1. Push to GitHub:
```bash
git add .
git commit -m "Initial AR sculpture experience"
git push origin main
```

2. Connect GitHub repo to Vercel:
   - Go to [vercel.com](https://vercel.com)
   - Click "Import Project"
   - Select your GitHub repository
   - Deploy automatically

## 🔧 Configuration

### Update Sculpture Location

Edit lines 147-149 in `index.html`:

```javascript
const SCULPTURE_LOCATION = {
    lat: 40.6928,  // Your sculpture latitude
    lng: -73.9875, // Your sculpture longitude
    radius: 10     // Detection radius in meters
};
```

### Firebase Setup (Phase 2)

1. Create project at [console.firebase.google.com](https://console.firebase.google.com)
2. Enable Realtime Database and Storage
3. Update Firebase config in `index.html` (lines 152-160)

## 🎯 AR Marker

Download and print the Hiro marker:
- [Download Marker](https://github.com/AR-js-org/AR.js/blob/master/data/images/hiro.png)
- Print at least 4x4 inches
- Attach to sculpture or test object

## 📋 Requirements

- **Mobile Device**: iOS Safari or Android Chrome
- **HTTPS**: Required for camera access (automatic on Vercel)
- **GPS**: For location-based unlocking
- **Camera**: For AR marker detection

## 🛠 Tech Stack

- **AR.js**: Marker-based AR tracking
- **A-Frame**: 3D/VR framework
- **Firebase**: Cloud storage and real-time database
- **Vanilla JavaScript**: No build step required
- **Progressive Web App**: Works directly in browser

## 📁 Project Structure

```
ar-sculpture-experience/
├── index.html          # Main application
├── package.json        # Project metadata
├── vercel.json        # Vercel configuration
├── .gitignore         # Git ignore rules
├── .env.example       # Environment variables template
└── README.md          # Documentation
```

## 🔐 Environment Variables

Create `.env.local` for local development:

```env
FIREBASE_API_KEY=your_api_key
FIREBASE_AUTH_DOMAIN=your_auth_domain
FIREBASE_DATABASE_URL=your_database_url
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_STORAGE_BUCKET=your_storage_bucket
FIREBASE_MESSAGING_SENDER_ID=your_sender_id
FIREBASE_APP_ID=your_app_id
```

## 🐛 Troubleshooting

### GPS Not Working
- Test outdoors for better GPS signal
- Check browser location permissions
- Use test mode for indoor development

### AR Not Detecting
- Ensure good lighting conditions
- Print marker at correct size (4x4 inches minimum)
- Hold phone 30cm-1m from marker
- Clean camera lens

### Camera Permission Denied
- Must use HTTPS (automatic on Vercel)
- Check browser settings
- Try different browser if needed

## 📚 Resources

- [AR.js Documentation](https://ar-js-org.github.io/AR.js-Docs/)
- [A-Frame Documentation](https://aframe.io/docs/)
- [Firebase Web Docs](https://firebase.google.com/docs/web/setup)
- [Vercel Documentation](https://vercel.com/docs)

## 📄 License

MIT License - feel free to use this project for your own installations!

## 🤝 Contributing

Contributions welcome! Please feel free to submit a Pull Request.

---

Built with ❤️ for interactive art installations