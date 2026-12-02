# KHMER WEDDING WEBSITE BUILDER PRO

**Premium Cambodian Traditional Wedding Invitation Website Platform**  
សិរីមង្គលអាពាហ៍ពិពាហ៍ — Digital Khmer Wedding Website Builder

---

## Key Features

1. **21 Traditional Khmer Wedding Templates**
   - Ancient Khmer Royal Wedding Style, Angkor Wat Golden Heritage, Khmer Royal Palace, Traditional Red & Gold, Khmer Apsara, Khmer Silk Pattern (Hol/Phamuong), Khmer Lotus Flower, Khmer Diamond Ornament (Pka Chan), Khmer Vintage, Cambodian Traditional Luxury, Pink & Gold, White & Gold, Emerald Royal, Traditional Temple, Floral Wedding, Royal Couple, Ancient Ornament, Premium Gold Luxury, Traditional Wood Carving, Modern Cambodian Wedding, and Crimson Night Gala.
   - Switch templates anytime **without losing wedding data**.

2. **Advanced Drag-and-Drop Website Editor**
   - Drag-and-drop section reordering across all 14 wedding sections.
   - Edit couple names, parents' names, dates (solar + Khmer lunar), ceremony schedules, invitation messages, and contacts.
   - Real photo uploads + interactive **Crop, Resize, Rotate, and Reposition** canvas editor.
   - Custom background image replacement & opacity control.
   - Khmer typography (`Moul`, `Preahvihea`, `Kantumruy Pro`, `Battambang`), colors, text scaling, and placeable Khmer decorative ornaments.
   - Live Desktop / Tablet / Mobile preview + automatic debounced saving.

3. **Google Maps Venue Navigation**
   - Location search, latitude/longitude pin customization, embedded interactive map, and one-tap **Get Directions** for Google Maps (Android & iPhone) and Apple Maps.

4. **Genuine KHQR Wedding Money Gift**
   - Upload genuine bank/Bakong KHQR images (ABA, ACLEDA, Wing, Bakong, etc.).
   - Optional EMVCo KHQR CRC-16 payload verification (never generates fake/invalid QR codes and never stores banking passwords).
   - Enlarge QR modal, download QR image, and copy account number.

5. **Khmer Wedding Background Music Player**
   - Pre-configured default title **"កូនក្រមុំបងគ្រាន់តែជាមនុស្សស្រីធម្មតា"** by **នី រតនា (Nii Ratana)**.
   - Supports uploading licensed audio files (`.mp3`, `.m4a`, `.wav`, `.ogg`) or authorized music/YouTube links, plus a built-in Web Audio Khmer pentatonic chime preview.
   - Play/pause, volume, mute/unmute, repeat, optional autoplay, and floating mini-player.

6. **Wedding Countdown, Photo Gallery, RSVP & Publishing QR**
   - Animated Khmer-numeral countdown timer (`Days`, `Hours`, `Minutes`, `Seconds`).
   - Multi-album photo gallery with Grid, Masonry, Slideshow, and traditional Khmer photo frames.
   - Public Guest RSVP form + Wishes Wall + Admin RSVP Dashboard with CSV export.
   - Publish to `/invite/<slug>`, generate & download invitation QR code, and share via Telegram, Facebook, and Messenger.

---

## Architecture & Tech Stack

- **Frontend (`/frontend`)**: Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS, `lucide-react`, `qrcode`, Khmer Google Fonts (`Preahvihea`, `Moul`, `Kantumruy Pro`, `Battambang`).
- **Backend (`/backend`)**: Node.js, Express.js, TypeScript, MongoDB (Mongoose), JWT (`jsonwebtoken` + `bcryptjs`), Multer + Cloudinary (or local `/uploads` adapter), Zod validation.

---

## Local Installation & Running

### 1. Backend Setup
```bash
cd backend
npm install
# Configure backend/.env (already initialized for local dev with MongoMemoryServer fallback)
npm run dev
```
The API server starts at `http://localhost:5000`.

### 2. Frontend Setup
```bash
cd frontend
npm install
# Configure frontend/.env.local
npm run dev
```
The web application starts at `http://localhost:3000`.

### 3. Running Tests & Production Builds
```bash
# Backend TypeScript build & integration tests
cd backend
npm run build
npm test

# Frontend production build & typecheck
cd frontend
npm run build
```

---

## Environment Variables

### `backend/.env`
- `PORT=5000`
- `MONGODB_URI=mongodb://127.0.0.1:27017/khmer_wedding_pro` (Atlas URI in production)
- `USE_MEMORY_DB_FALLBACK=true` (set to `false` in production)
- `JWT_SECRET=<strong-random-secret>`
- `FRONTEND_URL=http://localhost:3000`
- `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` (optional; falls back to persistent local `/uploads` when unset)

### `frontend/.env.local`
- `NEXT_PUBLIC_API_URL=http://localhost:5000`
- `NEXT_PUBLIC_APP_URL=http://localhost:3000`
- `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=` (optional; interactive map embed & OpenStreetMap place search work even without a key)

---

## Deployment Guide

1. **Database**: Provision a MongoDB Atlas cluster and copy the connection string into `MONGODB_URI`.
2. **Media Storage**: Create a free Cloudinary account and set `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET` in the backend environment.
3. **Backend Hosting (Render / Railway / Cloud Run)**:
   - Build command: `npm install && npm run build`
   - Start command: `npm start`
4. **Frontend Hosting (Vercel)**:
   - Root directory: `frontend`
   - Set `NEXT_PUBLIC_API_URL` and `NEXT_PUBLIC_APP_URL` to your deployed backend and frontend URLs.
