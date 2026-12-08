# APEX GARAGE

Premium automotive service website built with React, TypeScript, Vite, Three.js / React Three Fiber and Framer Motion.

## Run locally

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
npm run preview
```

## Configuration

Edit `src/config.ts` to replace the demonstration address, phone, messaging links and opening hours. Demonstration stats, reviews and photos in `src/App.tsx` must be replaced with verified business information and licensed assets before public launch.

## Booking form / backend

The booking form validates its fields in the browser. Without `VITE_BOOKING_ENDPOINT`, it runs in demo mode and logs the payload to the browser console; no message is sent to a real operator. To receive requests, implement a secure server endpoint and set `VITE_BOOKING_ENDPOINT` in your deployment environment. Keep Telegram bot tokens and other secrets on the server only. The server should validate and rate-limit requests before forwarding them to Telegram.

## 3D scene

The hero car is a procedural Three.js model made from 3D geometry, materials and lights. It does not depend on a remote model file. On low-power devices, reduce Canvas DPR in `src/components/CarScene.tsx` or replace the scene with a static poster fallback.

## Before launch

- Replace all demo contact details, reviews and performance statistics.
- Replace Unsplash demo photos with images you own or have permission to use.
- Connect the booking endpoint and add a real privacy policy / personal-data consent flow appropriate to your jurisdiction.
- Verify map location, messaging links and phone number.
