# NAVITARA

Platform mobilitas Indonesia versi beta, dirancang mobile-first seperti aplikasi
native: app bar, bottom navigation, perencana perjalanan antarkota dengan rute
jalan sebenarnya, peta Nusantara, jelajah kota berfoto asli, dan profil lokal.

Logo NAVITARA adalah huruf **N** yang digambar sebagai garis rute: titik putih
asal perjalanan, diagonal putus-putus, dan kotak oranye tujuan.

## Preview locally

Open `index.html` in a modern browser. The interactive map loads Leaflet and
OpenStreetMap tiles from the internet; city photos load from Wikimedia Commons
(CC BY/CC BY-SA, credits shown in the app). Road routing uses the public OSRM
service and reverse geocoding uses Nominatim, both on OpenStreetMap data.

## Current scope

- Mobile app shell (Beranda, Peta, Jelajahi, Profil) with bottom navigation
- 34 supported cities across Java, Sumatra, Kalimantan, Sulawesi, Bali,
  Nusa Tenggara, Maluku, and Papua, each with province, tagline, real
  attraction highlight, and honest main station/terminal/airport data
  (explicitly "no intercity train station" where there is none)
- Real geolocation with permission: the actual area name is resolved via
  Nominatim reverse geocoding (© OpenStreetMap), the nearest supported city
  is shown, routes start from the device's GPS point, and denied/timeout/
  unsupported states fall back honestly to a manual city picker
- Journey planner with autocomplete, origin/destination swap, and
  private-vehicle vs public-transport mode. Private-vehicle distance,
  duration, and map geometry come from real roads via OSRM
  (router.project-osrm.org); if routing is unreachable the app falls back to
  a clearly labelled straight-line estimate. Public-transport figures are
  estimated from road distance — official train/bus/flight schedules are
  not integrated yet, and the app says so
- Explore with live search (city, province, attraction, station/terminal/
  airport) plus category filters that actually filter, real city photos
  (Wikimedia Commons), and quick shortcuts
- Indonesia map (Leaflet + OpenStreetMap) with tappable markers for all 34
  cities and the real road-route geometry drawn on the map, plus an honest
  fallback if the map service cannot load
- Local profile: editable name with initials avatar, saved routes
  (favorites), search history with delete, and statistics — all stored only
  on the device (localStorage), tied to the local profile. There is no cloud
  account/login yet because NAVITARA has no server; the app explains this
  instead of faking a login
- Working settings: manual origin city, notification toggle, and
  Indonesian/English UI language, persisted on the device
- In-app notification panel and About dialog with real app information

## Remaining gaps (honest)

1. Official public-transit schedules/ticketing need operator data feeds.
2. Cloud accounts need a backend (auth + database) owned by the project.
3. OSRM/Nominatim public endpoints are for light use; a production launch
   should self-host or use a paid routing/geocoding provider.
