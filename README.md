# Trans

**A ride and delivery web app for motorcycles and cars**, with Trans Motor, Trans Mobil, Trans Mobil XL and Trans Kirim. Riders book, track, pay and rate. Partners go online, accept orders and earn. Everything runs in the browser on a city map the app draws itself.

**Live demo:** https://trans-bay.vercel.app

![Trans promo](assets/promo.gif)

## Previews

| | |
|---|---|
| ![Trans](assets/previews/preview-1.png) | ![Book a ride](assets/previews/preview-2.png) |
| ![Live trip](assets/previews/preview-3.png) | ![Trans Kirim](assets/previews/preview-4.png) |
| ![Partner mode](assets/previews/preview-5.png) | ![Receipts and TransPay](assets/previews/preview-6.png) |

## Features

- **Four services**, each with its own fare: Motor, Mobil (4 seats), Mobil XL (6 seats) and Kirim (courier, up to 20 kg).
- **A city map of its own**:
  - main roads, streets and alleys;
  - a river with bridges, and motorcycle-only footbridges.
  - Motorcycles can cut through alleys; cars cannot.
- **Fastest route by travel time**, computed separately for motorcycles and cars.
- **Transparent fares**:
  - minimum fare plus per-km rate, and a service fee;
  - rush-hour and low-supply pricing, capped at 1.5×;
  - promo codes with rules (first trip only, minimum fare);
  - a full breakdown before booking.
- **Nearest driver by road ETA**, not straight-line distance. A driver across the river may look close but be far by road.
- **Live trip**:
  - searching, then the driver on the way with ETA;
  - arrival, with a 4-digit trip PIN that starts the trip;
  - on the trip, then finished.
- **Safety and communication**:
  - chat with quick replies;
  - share trip details;
  - an emergency 112 button and a saved emergency contact;
  - a reminder to check the plate before boarding.
- **Fair cancellation**: free for 2 minutes after a driver is found. After that, or once the driver has arrived, a small fee applies.
- **Rating, tip and review**, then a full receipt in trip history.
- **Trans Kirim**: parcel contents, size surcharge, recipient and phone, a courier note, and optional parcel insurance.
- **TransPay wallet**: balance, top-up, transaction list, and automatic charges for trips and tips.
- **Partner mode**:
  - go online and receive orders with a 15-second countdown;
  - accept or skip;
  - enter the rider's PIN to start;
  - complete the trip and earn 80% of the fare;
  - daily stats, acceptance rate, and withdrawal to TransPay.
- **Responsive**: phone layout with a bottom sheet; desktop layout with the panel on the left and the map on the right.

## Screenshots

| Booking | Driver arrived | On the trip | Rating |
|---|---|---|---|
| ![](assets/screenshots/m-quote.png) | ![](assets/screenshots/m-assigned.png) | ![](assets/screenshots/m-ontrip.png) | ![](assets/screenshots/m-done.png) |

| Home | Partner order | Partner job | TransPay |
|---|---|---|---|
| ![](assets/screenshots/m-home.png) | ![](assets/screenshots/m-offer.png) | ![](assets/screenshots/m-job.png) | ![](assets/screenshots/m-wallet.png) |

![Fare comparison on desktop](assets/screenshots/d-quote.png)
![Driver on the way](assets/screenshots/d-assigned.png)
![On the trip with chat](assets/screenshots/d-ontrip.png)
![Trans Kirim parcel form](assets/screenshots/d-kirim.png)
![Trip receipt](assets/screenshots/d-receipt.png)
![Incoming partner order](assets/screenshots/d-offer.png)

## Tech

React 19 · TypeScript · Vite · Vitest. There is no backend: state lives in the browser. The core logic is covered by tests: the city graph (every point reachable by car and motorcycle, river crossings only at bridges), routing, fares and promos, driver matching, and the trip state machine (PIN, cancellation fees, rating).

## Honest notes

- The city, drivers, plates, vehicle positions and partner orders are **simulated** on the device. Movement is sped up 12× so a trip can be followed in about a minute.
- TransPay top-ups are simulated; no real money moves.
- The screenshots come from the running app with this simulated data.
- The source code is in a private repository and is available on request.

---

### Ringkasan (Bahasa Indonesia)

Trans adalah aplikasi web ojek, taksi dan kurir:
- **Layanan:** Motor, Mobil, Mobil XL dan Kirim.
- **Peta kota buatan sendiri.** Motor boleh lewat gang, mobil tidak.
- **Perjalanan:** tarif transparan dan promo, driver terdekat menurut jalan, PIN perjalanan, chat, bagikan perjalanan, tombol darurat 112, rating dan tip, serta riwayat dengan struk.
- **TransPay dan mode mitra**, dengan pendapatan 80% dari tarif.

Kota, driver dan pergerakannya disimulasikan. Kode sumber bersifat privat dan bisa diminta.
