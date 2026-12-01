# matem-atik

An Ionic + Angular mobile app skeleton for a math formula reference ("Formul Kazani"), wrapped for Android with Capacitor.

## Overview
A three-tab Ionic app aimed at learning basic math formulas. The tabs are Formulas, "Learned" and "Developer" (a short foreword). Content is in Turkish.

## Features
- Tab navigation (Formulas, Learned, Developer)
- Topic list for number basics: rational numbers, number systems, prime factors, divisibility, factorials, GCD/LCM, equations, inequalities, absolute value and exponents
- Capacitor Android project with icon and splash resources

The topic items are placeholders (no links); the formula content itself is not implemented.

## Tech stack
Angular 13, Ionic 6, Capacitor 3, TypeScript, SCSS.

## Getting started
```bash
npm install
npm start
```
This runs `ng serve`. For Android: `npm run build`, then `npx cap sync android` and open the `android/` folder in Android Studio.

## Project structure
- `src/app/tab1` to `src/app/tab3` - the three tab pages
- `src/app/tabs` - tab bar
- `android/` - Capacitor Android project
- `resources/` - icon and splash source images

## Notes
This is an early project from 2022 kept for reference; it is unfinished.
