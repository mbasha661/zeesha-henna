ZEESHA HENNA + NOOR — app prototype
===================================

LIVE LINK (installs on a phone)
  https://mbasha661.github.io/zeesha-henna/
  Open it in Chrome on Android, tap Install (or menu -> Install app).
  On iPhone Safari: Share -> Add to Home Screen.

HOW TO OPEN
  Double-click index.html. It runs in the browser with no server and no internet
  (all art is inline SVG, no image files). On a phone, send the file over WhatsApp
  and open it, or use zeesha-app-single.html — that one file is the whole app.

INSTALL AS AN APP (PWA)
  Open index.html in Chrome or Safari on the phone -> "Add to Home Screen"
  (Android: menu -> Install app). It then opens full-screen with its own icon.
  The service worker caches everything, so it works offline after the first load.
  Note: installing from a local file works on Android Chrome; iPhone Safari needs
  the file served over http(s) for Add to Home Screen to keep the icon. Nothing
  is hosted anywhere yet.

WHAT IS IN IT
  Two shops, one switcher at the top (like Swiggy's restaurant switcher):
  NOOR         abayas, hijabs, prayer sets, nikah pieces, 6 looks — from your
               Claude artifact, unchanged in content and art.
  ZEESHA HENNA henna cones (per-cone price), brushes, paste containers,
               combo offers, and the stencil customizer:
               pick a skin tone, pick a hand, drag designs onto it, order.

  One bag across both shops. Checkout splits the order per shop and opens a
  separate WhatsApp message for each shop with its own items and subtotal.

FILES
  index.html               the app (built — do not hand-edit)
  zeesha-app-single.html   same app as one self-contained file, easiest to share
  manifest.webmanifest     app name, colours, icons (for install)
  sw.js                    offline cache
  README.txt               this file

  The app icons are embedded inside manifest.webmanifest, so there are no
  separate image files to keep track of.

DEMO DATA — REPLACE BEFORE GOING LIVE
  * Zeesha Henna prices (cones, brushes, containers, combos) and all Noor prices
    are placeholders carried over from the artifact's demo data.
  * Zeesha Henna order WhatsApp number is 97863 95076 (from the Instagram bio) —
    confirm it is the number orders should go to.
  * Noor order number is a placeholder in the source.
  * Stencil pricing (199 with 2 designs, 49 per extra) is a proposal, not real.
  Where: search index.html for "919786395076" (Zeesha) and "919876543210" (Noor),
  and the price fields at the top of the script for the catalogue.

REBUILDING
  The app is assembled from parts by build.py (Noor base + henna shop + shell).
  Change a part, run: python3 build.py   — it regenerates index.html and the
  single-file version. Editing index.html directly gets overwritten.
