# Wander: plan outings in any city

A free web app for your iPhone that works like a native app. Browse cafés, restaurants, gaming, shopping, attractions, nature, nightlife, movies and arts, road trips and events in your city (set it in Settings; it starts as Bengaluru). Filter by budget, distance, rating and open now. Plan outings, add them to Apple Calendar, open directions in Google Maps, and track what you spend each month.

- **No server, no sign-in, no ads.** It's 6 files on GitHub Pages, which is free.
- **Plans, saved places and settings are stored on your iPhone.** Use Settings › Back up now and then.
- **Place data:** your free Google Maps Demo Key gives Google's listings. Without a key, or if Google fails, the app switches to OpenStreetMap automatically. Every place has an "Open in Google Maps" button for photos and reviews.

## 1. Put it online (free, about 5 minutes)

1. Create a free account at https://github.com.
2. Click **+ › New repository**, name it `wander`, set it to **Public**, and click **Create**.
   GitHub Pages is free for public repositories. The code is public, but your plans aren't, because they stay on your phone. Your Google key isn't in the code either; you paste it into the app.
3. Click **uploading an existing file** and drag in all 6 files: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`. Then click **Commit changes**.
4. Go to **Settings › Pages**. Under *Branch*, choose **main** and **/(root)**, then click **Save**.
5. After about a minute, your app is at **https://YOUR-USERNAME.github.io/wander/**

## 2. Install it on your iPhone

1. Open that link in **Safari**.
2. Tap **Share › Add to Home Screen › Add**. It gets its own icon and opens full screen, without Safari's address bar.

## 3. Turn on Google listings (free Demo Key, no card)

1. On a computer or phone, sign in with a **personal Gmail** account (not a work account). Go to https://developers.google.com/maps/demo-key and tap **Get a Demo Key**.
2. Accept the terms and copy the key it shows.
3. In Wander, tap the **gear icon › Google Maps Demo Key**, paste the key, tap **Test key**, then **Save**.

About the Demo Key:
- It doesn't include photos or reviews. Ratings and price levels may or may not come through. If they don't, the app shows category-based cost estimates (marked ≈) and the "Open in Google Maps" button has the rest.
- It has a daily limit. When it runs out, the app switches to OpenStreetMap until the next day. Google says there are no charges.
- Google describes it as a key for trying things out. If it stops working one day, you can create a regular key with billing in Google Cloud and paste that in instead, with nothing to rebuild.

## 4. How it works

| | |
|---|---|
| **Wander** | Pick one or more types. **Area** sets where to look: home, Near me, the city centre, or any neighbourhood you search for and how far. **Filters** sets budget per person, distance, open now, rating and sort order. **Surprise me** picks one place for you. **Plan a day** builds brunch, something fun, a sunset spot and dinner close together and within budget; **swap** any stop. Every place shows the estimated ₹ per person, plus the distance, drive time and petrol cost from Bidadi. |
| **Place** | Directions from home, Google Maps, Save, Share or Website, cost, and **Plan it**. |
| **Plan it** | Set date, time, duration, people, cost and notes. **Also add to Apple Calendar** creates an event with the address, cost, a directions link and a *time to leave* alert based on the drive from Bidadi. |
| **Plans › Trips** | Multi-day trips with destination, dates, people, budget and who's coming. **Getting there** shows the real drive, petrol and tolls, with petrol, food and break stops along the way; tap a stop to add it to your route. Each day shows weather and sunset, its plans and stays. Also on each trip: **Add to this day**, stays (paste the booking text and the booking ID and amount are filled in), documents, **Check** (re-checks every place's hours and status and looks for clashes), and one tap to add the whole trip to Apple Calendar. |
| **Plans** | Upcoming outings grouped by day, with the weather and any warnings. **Route** opens the whole day as one Google Maps route. **Calendar** adds the whole day. When an outing is over, tap **Mark as done** and enter what you spent. |
| **Money** | Left to spend this month, a breakdown by type, what you spent, and outings still waiting for a spend entry. Change the budget in Settings. |
| **Split** | Add friends (with their UPI IDs), log who paid and split equally or by exact amounts. See who owes whom, settle up, pay by UPI, send a reminder, or share a summary. A plan's **Split** button fills in the expense for you. |
| **Saved** | **Places** (starred), **Lists** (your own lists, no size limit, shareable), **Memories** (rating, would you go again, notes and photos for every outing you finish) and **Wallet** (tickets, bookings and ID saved on the phone, which open without signal). |
| **Events** (chip) | Shows events you've added, and links to BookMyShow, District and Google. Copy an event's link, then tap **Add an event from a link**. |

**Adding to Apple Calendar:** tapping it downloads a `.ics` calendar file. On iPhone, Safari asks to open it, then shows **Add to Calendar** / **Add All**. If you see a Download prompt instead, tap the file in **Downloads** to open it.

## Accuracy checks built in

- **Real drive times:** routes come from Google's route service (with traffic and toll estimates) when the Demo Key is added, otherwise from OpenStreetMap's free routing. Alerts use the real drive time plus your extra minutes.
- **Warnings before you go:** a warning shows when a place is permanently or temporarily closed, closed that day, not open yet, or closing before your plan ends. It also flags plans that overlap or don't leave enough time to drive between them, and rain on outdoor plans.
- **Re-check:** any Google place can be re-checked live; a trip's **Check** button re-checks every place in it.
- **Weather** comes from Open-Meteo (free) for up to 16 days ahead, including sunset time.
- Anything estimated is marked ≈, and every place shows where its information came from and when it was last checked.

## 5. Add places from Google Maps

**Easiest way (works in the Home Screen app):** in Google Maps, open a place, tap **Share › Copy**. In Wander, go to **Saved › + › Paste Google Maps link**, then tap **Save place**. Tap **Find on Google** to fill in the address and location from the name.

**Share-sheet shortcut (optional):**
1. Open the **Shortcuts** app and tap **+**.
2. Tap the **ⓘ** button and turn on **Show in Share Sheet**. Set it to receive **URLs** and **Text**.
3. Add the action **URL Encode** and set it to encode *Shortcut Input*.
4. Add the action **Text** and type: `https://YOUR-USERNAME.github.io/wander/#add=` then insert the *URL Encoded Text* variable after it.
5. Add the action **Open URLs**, using the Text from step 4.
6. Name the shortcut **Add to Wander**.

In Google Maps (or BookMyShow), tap **Share › Add to Wander**. Event links open the **Add event** form; place links open **Add a place**.

⚠️ **iOS limitation:** Shortcuts open links in Safari, and iPhone keeps a Home Screen app's data separate from Safari's. So places added through the shortcut land in the Safari copy of Wander. If you want to use the shortcut, use Wander in Safari: keep it as a bookmark or pinned tab rather than a Home Screen icon. Otherwise, use the Copy › Paste method above.

## Files

```
index.html            the whole app (HTML, CSS, JavaScript; no external code)
manifest.webmanifest  name, icon and colours for the Home Screen
sw.js                 makes the app open offline (searches still need internet)
icon-*.png            app icons
```

## Safety

- The app doesn't load any code from other websites. It only sends requests to fetch data: Google's Places and Routes APIs (if you added a key), OpenStreetMap (places, routes and stops), Nominatim (finding areas) and Open-Meteo (weather).
- Your key and data never leave your phone except in those place searches.
- The only permission it asks for is your location, and only when you choose **Near me** or **Use my current location**.

Place data: Google Maps, and © OpenStreetMap contributors (ODbL).
