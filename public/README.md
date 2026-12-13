# CardFlow PWA — Prototype 0.1.0

A mobile-first Next.js PWA prototype for scanning business cards, running browser-side OCR, reviewing extracted fields individually, and saving contacts locally in IndexedDB.

## Requirements
- Node.js 20.9 or newer
- npm

## Run locally
```bash
npm install
npm run dev
```
Open http://localhost:3000.

Camera access requires a secure context (HTTPS) or localhost. On iPhone, use a deployed HTTPS preview to test camera and Add to Home Screen. The app uses browser-side Tesseract.js OCR (English model initially); OCR results must be reviewed manually.

## Current prototype features
- Mobile-first responsive interface
- Camera capture using browser MediaDevices API
- Multi-image import (up to 20 per selection)
- Browser-side OCR using Tesseract.js
- Editable individual review form
- Local contact persistence using IndexedDB
- Search, tag filtering, contact editing/deletion
- VCF and CSV export
- PWA manifest and service worker

## Not yet implemented
- Supabase authentication/cloud sync
- Server-side AI enrichment (requires secured server API key)
- Direct write into iOS Contacts (web apps use VCF export/import)
- Robust multilingual OCR, card-edge detection, image enhancement, and production QA
- Automated tests and production deployment

## Deployment
Deploy this repository to Vercel or another Node-compatible HTTPS host. Set the root directory to the project root and use the default Next.js build command (`npm run build`). Camera and PWA installation require HTTPS.
