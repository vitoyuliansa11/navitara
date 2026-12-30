# NAVITARA

Platform mobilitas Indonesia versi beta, dirancang mobile-first seperti aplikasi
native: app bar, bottom navigation, perencana perjalanan antarkota, peta
Nusantara, jelajah kota berfoto asli, dan profil.

Logo NAVITARA adalah huruf **N** yang digambar sebagai garis rute: titik putih
asal perjalanan, diagonal putus-putus, dan kotak oranye tujuan.

## Preview locally

Open `index.html` in a modern browser. The interactive map loads Leaflet and
OpenStreetMap tiles from the internet; city photos load from Wikimedia Commons
(CC BY/CC BY-SA, credits shown in the app).

## Current scope

- Mobile app shell (Beranda, Peta, Jelajahi, Profil) with bottom navigation
- Real geolocation with permission: nearest supported city becomes the origin,
  with an honest manual city picker fallback (denied/timeout/unsupported)
- Journey planner for 10 supported cities with autocomplete, origin/destination
  swap, private-vehicle vs public-transport mode, and clearly-labelled beta
  distance/duration estimates (straight-line intercity distance, not road routing)
- Popular routes, quick shortcuts (station/terminal/airport/tourism), and
  explore categories that actually filter, including real main
  station/terminal/airport names per city
- Indonesia map (Leaflet + OpenStreetMap) with tappable city markers and a
  dashed origin→destination route line, plus an honest fallback if the map
  service cannot load
- Saved routes (favorites), search history with delete, and profile statistics,
  all stored only on the device (localStorage)
- Working settings: manual origin city, notification toggle, and
  Indonesian/English UI language, persisted on the device
- In-app notification panel and About dialog with real app information

## Next engineering steps

1. Add geocoding and road-routing services for real routes.
2. Add public-transit feeds and routing coverage where data is available.
3. Expand supported cities beyond the current 10.
