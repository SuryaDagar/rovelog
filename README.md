# <img src="logo.svg" alt="RoveLog logo" width="40" height="40" align="top"> RoveLog

**Turn any location input into shareable travel recap videos, exact-coordinate PDFs, and Google Maps navigation links—made in your browser and privacy-first.**

[![Live Site](https://img.shields.io/badge/Live%20Site-RoveLog-2ea44f?style=for-the-badge)](https://rovelog.in/)
![Privacy](https://img.shields.io/badge/Files-Stay%20On%20Your%20Device-blue?style=for-the-badge)
![OpenStreetMap](https://img.shields.io/badge/Maps-OpenStreetMap-7EBC6F?style=for-the-badge&logo=openstreetmap&logoColor=white)

**Nothing to install. No account. Your files stay with you.**

RoveLog is a lightweight web tool built to make travel easier and help you turn any journey into shareable visual stories and practical route guides.

<p align="center">
  <img src="rovelog-demo.gif" alt="A route drawn on the map, city by city, ending in a trip summary" width="270">
</p>

![RoveLog on a laptop: the video, its controls and the trip figures side by side](rovelog-screenshot.jpg)

*Both show a sample trip, not anyone's real travels.*

---

## ✨ Features

* **Flexible Location Input:** Generate animated travel recaps from any location input—no platform lock-in required. Reads Google Timeline JSON, GPX, KML, KMZ, GeoJSON, TCX, FIT, NMEA, IGC, CSV and ZIP files.
* **Itineraries and Typed Trips:** Upload a PDF, DOC or DOCX itinerary, or type the places, and see the trip on the map. Coordinates and links from Google Maps, OpenStreetMap, Apple Maps and other maps work too.
* **Find a Trail:** Search for a hike or trek by name or place, such as Hampta Pass, and turn it into a video, a PDF or a trail file. Choose the days and the start date, walk it there and back, or start from the other end. Well-known treks are kept in the page, so they show as you type, even with a spelling slip or when the online search is busy. Trails come from OpenStreetMap volunteers and can be wrong or out of date, so check locally before you walk.
* **Flights, Trains and Buses:** "Flight or train" on the first screen shows the route of a flight number, or of an Indian train by its number, name or two cities, and puts it in your trip. For a train it shows the days it runs, its classes, every stop in the timetable, and where it should be now by the timetable. "Live route" shows a flight on a live map, and a link opens NTES, the official Indian Railways site, for the live status of a train. In a typed trip, add a flight number and RoveLog finds its airline and cities (check them with your ticket), or an Indian train number and it fills in the train's name, cities and times from the 2026 timetable. Other trains and buses can be typed in with their times. They show in the video and the PDF, and are read from pasted itineraries.
* **Recap:** One trip, a month or the whole year in one video: distance, cities, countries, the longest stretch and how you got around.
* **Your Photos on the Route:** Photos appear in the video where they were taken, and can be added to the PDF.
* **Share-Ready Video Exports:** Render smooth travel recap videos in **9:16** (vertical) or **16:9** (landscape) aspect ratios with live distance counters and trip summaries.
* **Video Styles:** Classic, Vintage map, Night neon and Minimal. Each changes the map, route line, lettering and photo frames together.
* **Your Own Title and Name:** Put "Our Ladakh Ride" and your names on the opening and closing screens.
* **Your Own Music:** Add a song from your device, and arrivals and photos land on its beat. The song is not uploaded.
* **Surprise Me:** One tap picks a style, length and camera.
* **Poster to Print:** One A4 page with your route, dates and distance.
* **My Trips:** Saved trips stay in your browser, on your device. Come back, edit them and make another video.
* **Add to Home Screen:** Opens full screen from its own icon.
* **26 Languages:** English, Hindi, Bengali, Marathi, Telugu, Tamil, Gujarati, Urdu, Kannada, Odia, Malayalam, Punjabi, Spanish, French, German, Portuguese, Italian, Russian, Chinese (simplified), Japanese, Korean, Arabic, Indonesian, Turkish, Vietnamese and Thai. RoveLog opens in the language of your browser, and you can change it at the top of the page. The videos, the poster and the PDF use it too; place names stay as they are. The words are at the end of `index.html`: corrections are welcome.
* **Shareable PDF Journals:** Export a clean, shareable PDF itinerary complete with **exact coordinates** for every stop.
* **Trail Files:** Save the path as **GPX** and open it in apps such as Organic Maps or OsmAnd.
* **Elevation Gain:** See how much you climbed, estimated from terrain heights when your file has none.
* **One-Click Navigation Links:** Automatically includes **shareable Google Maps navigation links** so friends, family, or fellow travelers can follow your exact route.
* **Privacy-First:** Your travel files, photos and finished videos stay on your device and are never uploaded. Maps, terrain heights and fonts load from other services, which can see your IP address and roughly which areas you view. When you type a trip, place names and coordinates can go to OpenStreetMap search and routing services. When you look for a trail, your search goes to those search services and to the Overpass API. A flight number you type goes to adsbdb. Train numbers are looked up inside the page. Only when you ask for a live route does adsb.lol, Flightradar24 or NTES open with your flight or train number.
* **Hide My Home:** Leave out the area around your home before you share a video.
* **Modern Glass UI:** Switch effortlessly between **Light Mode** and **Dark Mode** on clean OpenStreetMap visuals.

---

## 🚀 How to Use

1. Visit **[RoveLog](https://rovelog.in/)**.
2. Enter or upload your travel locations.
3. Customize your view, theme (Light/Dark), and aspect ratio (`9:16` or `16:9`).
4. Preview your animated route and export your **video**, **shareable PDF with exact coordinates**, or **Google Maps navigation link**.

---

## 🐞 Something Not Working?

[Report an issue](https://github.com/SuryaDagar/rovelog/issues/new) and say which phone or computer and browser you use. Issues are public, so please don't attach your travel files.

---

## 🛠️ Built With

* **HTML5 / CSS3** — Responsive glassmorphic interface
* **JavaScript** — Local route processing, canvas animation, video & PDF export
* **OpenStreetMap** — Free, open-source map imagery, and the trails (© OpenStreetMap contributors, ODbL)
* **OpenFreeMap** — The map in saved videos, and everywhere when OpenStreetMap does not answer (© OpenMapTiles, data from OpenStreetMap)
* **MapLibre GL JS** — Draws the OpenFreeMap map in the browser; loaded from jsDelivr only when needed (BSD-3-Clause)
* **adsbdb** — Finds the airline and cities of a flight number
* **adsb.lol** — Live map of a flight (open data, ODbL)
* **Trains at a Glance 2026** (Railway Board, Indian Railways) — Names, days, classes, stops and times of Indian trains, read with the help of [railways-mcp](https://github.com/shubhamyadav8901/railways-mcp) (Apache License 2.0)
* **Overpass API** — Finds the trails in OpenStreetMap

---

## 👨‍💻 Author

**Surya Dagar**
* **Website:** [RoveLog](https://rovelog.in/)
* **Instagram:** [@surya.dagar](https://instagram.com/surya.dagar)
