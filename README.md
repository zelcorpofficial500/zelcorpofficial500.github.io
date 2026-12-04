# Zel Salon booking site

Public front door for the Zel Salon booking system: https://zelcorpofficial500.github.io

`index.html` is the booking page itself, made from the booking system's `Index.html` by `tools/build-site.js`
(do not edit it here). It opens at once and talks straight to the booking system on Google Apps Script for
services, times, stylists and bookings. No booking data is kept here.

`frame.html` is the older version that shows Google's own copy of the booking page in a frame; it is kept as a backup.

- Clients: https://zelcorpofficial500.github.io
- Backup (Google's copy): https://zelcorpofficial500.github.io/frame.html
- Staff: https://zel-salon-staff.web.app (its own app on Firebase Hosting, see staff-app/; old ?page=staff and /staff/ links redirect there)
