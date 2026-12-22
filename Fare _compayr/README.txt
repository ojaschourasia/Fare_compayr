FareScout India
===============
A single-file website that compares estimated fares for Rapido, Ola, Uber,
inDrive and Jugnoo across India, with a live GPS trip tracker.

FILES
  index.html   the whole site (no build step, no dependencies, no sign-in)

RUN IT
  Double-click index.html to open it in a browser, or host the file anywhere.

HOST IT FREE (any one of these)
  Netlify    Drag the folder onto app.netlify.com/drop
  GitHub     Push index.html to a repo, then Settings > Pages > deploy from main
  Cloudflare Pages, Vercel, or any static web host also work

IMPORTANT
  - Search for every place in India uses OpenStreetMap (Photon and Nominatim)
    and road distance uses the OSRM demo server. These need an internet
    connection and work when the file is hosted or opened from your own
    device. Offline, the site falls back to 150+ built-in cities and
    landmarks, and you can type "latitude, longitude" or the trip distance.
  - Location features (current location, live tracker) need HTTPS or
    localhost. Hosting on the services above gives you HTTPS.
  - For heavy public traffic, use your own geocoding and routing service
    instead of the free public servers.
  - Fares are estimates from rate cards and reports, not live prices from
    the apps. None of them offer a free public price feed. Always confirm
    the final fare in the app. Check "How fares are estimated" in the page
    footer. Fare numbers live in the F table near the top of the script, and
    app availability in the A, JG and CH values, so they are easy to update.
  - The optional "Locate with Claude" search row only appears inside
    claude.ai and is simply hidden elsewhere.
