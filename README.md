# ae-redmi4-dash

The web page for a small home-lab dashboard running on an old Redmi 4 (santoni) in Termux. It shows the
phone's CPU (per core), memory, storage, battery and temperatures, and keeps watch on a second phone server
with a 24-hour up/down strip. Plain HTML, CSS and JavaScript in one file, no build step, light and dark themes.

The server that feeds it (`/api/stats`, `/api/peer`) is kept in a separate private repo.
