# WanderPlan: plan outings, weekends and nights out

A free web app for your iPhone that works like a native app. Browse cafés, restaurants, gaming, shopping, attractions, nature, nightlife, movies and arts, road trips and events in your city (set it in Settings; it starts as Bengaluru). Filter by budget, distance, rating and open now. Plan outings, add them to Apple Calendar, open directions in Google Maps, and track what you spend each month.

- **No server, no sign-in, no ads.** It's a handful of files on GitHub Pages, which is free.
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
3. In WanderPlan, tap the **gear icon › Google Maps Demo Key**, paste the key, tap **Test key**, then **Save**.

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

**Easiest way (works in the Home Screen app):** in Google Maps, open a place, tap **Share › Copy**. In WanderPlan, go to **Saved › + › Paste Google Maps link**, then tap **Save place**. Tap **Find on Google** to fill in the address and location from the name.

**Share-sheet shortcut (optional):**
1. Open the **Shortcuts** app and tap **+**.
2. Tap the **ⓘ** button and turn on **Show in Share Sheet**. Set it to receive **URLs** and **Text**.
3. Add the action **URL Encode** and set it to encode *Shortcut Input*.
4. Add the action **Text** and type: `https://YOUR-USERNAME.github.io/wander/#add=` then insert the *URL Encoded Text* variable after it.
5. Add the action **Open URLs**, using the Text from step 4.
6. Name the shortcut **Add to WanderPlan**.

In Google Maps (or BookMyShow), tap **Share › Add to WanderPlan**. Event links open the **Add event** form; place links open **Add a place**.

⚠️ **iOS limitation:** Shortcuts open links in Safari, and iPhone keeps a Home Screen app's data separate from Safari's. So places added through the shortcut land in the Safari copy of WanderPlan. If you want to use the shortcut, use WanderPlan in Safari: keep it as a bookmark or pinned tab rather than a Home Screen icon. Otherwise, use the Copy › Paste method above.

## 6. Invite friends with one link

In **Plans › + › Invite friends** (or **Invite** on any place), add 2–4 date options, a few places, the cost per person, your UPI ID and a "who brings what" list. Then send the link on WhatsApp. Friends open it in Safari with no app and no sign-in, and they can:

- reply In, Maybe or Can't, and say if they're bringing someone
- vote on the dates and places
- pick a task (cab, cake, speaker)
- pay their share by UPI and mark it as paid
- on the day, tap Leaving now, 10 min away or Here

You see the counts, votes, tasks and money received. Tap **Lock it in** to pick the final date and place. That adds it to your Plans and Calendar, and your friends' links switch to "It's on" with a calendar button.

**To see friends' replies inside the app, set up a free shared space once (about 5 minutes):**
1. Sign up at **supabase.com** (free plan, no card) and create a project.
2. In the app, go to **Settings › Shared plans › Copy setup code**. In Supabase, open **SQL Editor**, paste the code and press **Run**.
3. In Supabase, open **Project Settings › API**. Copy the **Project URL** and the **anon public** key into the app's Settings, then tap **Test connection**.

Friends can only reach a plan through its link. They can't list or change other plans, and only you can edit your plan. Each reply is tied to the phone it was sent from, so nobody can overwrite someone else's reply.

Without this setup, invite links still work, but friends reply on WhatsApp instead of in the app.

## 7. Offers and prices

A place's sheet shows **Find offers** for cafés, restaurants and nightlife: District, Swiggy Dineout, EazyDiner, Zomato and magicpin. For hotels, homestays and villas (the new **Stays** filter), it shows **Compare prices**: Google Hotels, MakeMyTrip, Goibibo, Agoda, Booking.com and Airbnb. Each link opens a search for that place on the site, because offers change daily. You can also add a stay to a trip straight from its sheet.

## 8. Entry and timing facts

On any place, tap **Entry & timings › Update** to note:
- cover charge and whether it's redeemable;
- stag, couple and ladies entry;
- dress code and happy hours;
- last entry, gate times and the day it's closed;
- entry fee, permits and parking;
- Wi-Fi and sockets.

Each fact shows who confirmed it and when. If you've set up the shared space, your friends see the same facts. Plans warn you if:
- you arrive after last entry or the gates close;
- the place is closed that day;
- there's no stag entry;
- the info is more than 2 months old.

## 9. Best order for a day

On **Plans**, any day with two or more places shows **Best order**. WanderPlan works out the order with the least driving, starting from home (or your stay on a trip) and coming back. It shows the time, km and petrol saved and the new times before you change anything.

- It keeps your rhythm: brunch stays in the morning, drinks stay in the evening, no pub before noon, and nothing is moved to a time the place is closed.
- Events keep their fixed time, and other stops are planned around them.
- If a day is too packed (something would start after 3 AM), it tells you instead of squeezing it in.

Road distances come from OpenStreetMap's free routing server, with time added for city traffic.

## 10. Open in Google Maps

- **Plans › Maps** on any day opens turn-by-turn directions through every stop, in order. Choose from home, a round trip back home, or from where you are now. Longer days open in parts, because Google Maps takes up to 10 stops per route.
- **Download map file (.kml)** from any day, trip, list or your Saved places. On mymaps.google.com: Create a new map › Import › choose the file. It then shows in the Google Maps app under Saved › Maps, with pins grouped by type and the route drawn.

## 11. Plan together, live

Open a group plan and tap **Co-plan** to send an edit link. Co-planners can change everything with you:
- dates, places and tasks;
- the final pick;
- the **Stops** for the night, for example dinner, then drinks, then dessert, with estimated times, **Best order** and **Google Maps**.

Everyone's changes merge and show up on each phone within a few seconds, without refreshing. Friends with the normal invite link can't edit, but they see the stops and can **suggest a place**. You can add their suggestion to the vote or as a stop with one tap. Locking in adds every stop to your Plans and Calendar.

This needs the free shared space from section 6. Nothing new to set up.

## 12. Find places in a post

Tap **Find places in a post** in the + menu, the Saved tab or Wander. Then paste any of these:
- an Instagram caption;
- a YouTube description;
- a WhatsApp message;
- a link to an article like "10 best cafés in Bangalore".

WanderPlan picks out the place names (numbered lists, 📍 pins, @handles, headings) and finds each one on Google Maps near you. You tick the ones you want and save them to Saved or as a new list. Instagram and Facebook links need a login, so for those, paste the caption text instead.

**Like a Chrome extension:** in Settings › Save places from anywhere, copy the bookmark. Add it as a bookmark in Chrome or Safari, on a computer or your iPhone. On any blog, tap the bookmark and WanderPlan opens with that page's places.

## Measured from where you are

Distances, drive times, petrol, "leave by" times, directions, best order and Google Maps routes are all worked out from **your current location**. The app asks for location permission once and updates it when you reopen it. To measure from home instead, open **Settings › Measure from › Home**. If location is blocked, the app uses home until you allow it in iPhone Settings › Privacy & Security › Location Services › Safari Websites.

On a trip, future days are measured from your stay. On the day itself, they're measured from wherever you are.

## Promo video

Two 45-second versions of "The Friday Night Problem", with music and a voice-over:
- [Vertical 9:16](promo/WanderPlan-promo-vertical-9x16.mp4), for Instagram Reels, Shorts and WhatsApp status
- [Landscape 16:9](promo/WanderPlan-promo-landscape-16x9.mp4), for YouTube, laptops and presentations

All venues and people in it are made up, and the music and voice were generated, so it's free to post.

## Files

```
index.html            the whole app (HTML, CSS, JavaScript; no external code)
manifest.webmanifest  name, icon and colours for the Home Screen
sw.js                 makes the app open offline (searches still need internet)
icon-*.png, favicon.png  app icons
logo.svg              the WanderPlan logo
```

## Safety

- The app doesn't load any code from other websites. It only sends requests to fetch data: Google's Places and Routes APIs (if you added a key), OpenStreetMap (places, routes and stops), Nominatim (finding areas), Open-Meteo (weather), OpenStreetMap's free routing server (best order), r.jina.ai (only when you paste an article link, to read the page) and, only if you set it up, your own Supabase project (shared plans and entry facts).
- Your key and data never leave your phone except in those place searches. Shared plans hold only what you put in the plan and friends' replies.
- The only permission it asks for is your location, and only when you choose **Near me** or **Use my current location**.

Place data: Google Maps, and © OpenStreetMap contributors (ODbL).
