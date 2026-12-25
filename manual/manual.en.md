# Shopp-y user manual

Shopp-y keeps your products, the shops that sell them and one shopping list, and tells you when you are near a shop with something to buy. Everything stays on your phone and in the backup places you choose.

Other languages: [Deutsch](manual.de.md) · [Français](manual.fr.md) · [Italiano](manual.it.md) · [Lëtzebuergesch](manual.lb.md)

## Getting started

### Installing and updating

Shopp-y is not on the Play Store. Install the APK from the latest release on the [releases page](https://github.com/yank555-lu/shopp-y-releases/releases/latest). Android asks once to allow installing apps from that source.

After that, the app updates itself. It looks for a new version when you open it (at most every 3 hours) and once a day. A notification appears once per new version; tapping it opens **Settings > Updates & about**, where you download and install it. You can also check by hand there, or switch the check off.

### Moving from the old Shopp-y

Shopp-y got a new internal name, so Android sees it as a different app. An old Shopp-y can't update itself to the new one: its update ends with an error. Move over once on each device:

1. In the old Shopp-y, make a backup (**Settings > Backups > Back up now**) and check that it says "checked ✓".
2. Install the new one from the [releases page](https://github.com/yank555-lu/shopp-y-releases/releases/latest). Both apps are now on the phone; the new one starts empty.
3. In the new one, restore that backup with **A file...** and check that everything is there.
4. Uninstall the old Shopp-y. Until then, both send shop alerts.
5. In the new one, add your backup destinations and their passwords again, and allow location and notifications.

If your backups only go to a server, first copy the newest file to the phone, or add that destination in the new app and restore from there.

### First start

A short guided tour (9 pages) explains the main ideas: shops, products, the list, auto-buy, health watch, alerts, settings and backups. The alerts page has two buttons to allow location all the time and notifications. You can rerun it any time from **Settings > Updates & about > Show the guided tour**. This manual opens from **Settings > Updates & about > User manual**.

### The four tabs

| Tab | What it is for |
| --- | --- |
| List | What to buy, ticked off as you go |
| Products | Everything you buy, with photo, unit, category, shops, barcode and auto-buy |
| Shops | Where you buy, with position and alert zone |
| Settings | Look and feel, list behaviour, alerts, catalog, backups, updates |

Swipe left or right anywhere on a tab to move to the next or previous one.

### Permissions

| Permission | Why | Without it |
| --- | --- | --- |
| Location (while using) | Pick the shop you are in, distances, "shops nearby" | Lists show all shops, no distances |
| Location (all the time) | Shop alerts and clearing when you leave a shop | No shop alerts |
| Notifications | Shop alerts, update notices | No notifications |
| Install unknown apps | Installing updates from inside the app | Install new versions by hand |

Taking photos and scanning barcodes need no camera permission: your camera app and Google Play services do the work and hand back only the result.

## Shopping list

The List tab shows only products you marked as needed, each with the quantity you want. Items still to buy are on top; picked-up items move to a faded section below until they are cleared.

### Choosing a shop

The **Shop** dropdown at the top filters the list:

- **All shops** shows everything.
- **Shops within xx km** shows only items sold at a shop within the distance set in Settings (1 to 200 km, default 10). It only appears when the phone knows where it is.
- **A single shop** (listed nearest first, with its distance) shows only what that shop sells.

When the list opens, it picks the shop whose zone you are standing in. Otherwise it picks "Shops within xx km" when your position is known, and "All shops" when it isn't. Opening the list from a shop alert shows that shop. When you walk into a shop's zone, or come back to the app while in one, the list switches to that shop. A shop stays in the dropdown while it has items on the list, picked-up ones included, so it doesn't jump away when you pick the last item. Products with no shop appear only under "All shops".

### Ticking things off

- **Tap** an item to mark it picked up. If more than one is left, Shopp-y asks how many you took, with a "keep the rest on the list" box (on by default).
- **Tap a picked-up item** to put it back on the to-buy part. Shopp-y asks first, so a stray tap doesn't undo it; if you picked up more than one, you also choose how many go back.
- **Long-press** an item to open the product.
- A product picked up in one shop is picked up everywhere.
- Each row shows the photo, the name with its category below in grey (left out in "Grouped by category", where the heading already names it), and on the right the quantity with the unit's short name ("1.5 kg") in a rounded box. The web link is on the product page (long-press).

### Scanning to tick off

The scan button (bottom right) reads a barcode with the camera. It searches the whole list, whichever shop is selected.

| You scan | What happens |
| --- | --- |
| A product on the list | Ticked off, same as tapping it |
| A product already picked up | A short message says so |
| A product you have, not on the list | A popup asks how many you took and adds it already picked up. If you are in a shop's zone that doesn't sell it yet, "Also sold at (shop)" is offered (checked) |
| An unknown barcode | Offers to create a new product with the barcode filled in, looked up in Open Food Facts, and the shop you are in already ticked |

### Sorting and grouping

The sort button offers **Category**, **Grouped by category** and **Name**. Grouped shows collapsible category headers with a count; the fold/unfold-all button appears in the top bar in that mode. The starting choice is set in **Settings > Display > Default sort order**; a choice made on the tab holds until the app is closed. Grouped views can start with all categories open (expanded) or folded shut (collapsed).

### Clearing picked-up items

Picked-up items are removed from the list (the products stay in your catalog):

- at a set time each day (Settings, default 04:00),
- when you leave a shop's zone (Settings, needs location all the time),
- or at once with the clear button in the top bar.

## Products

The Products tab is your catalog: everything you ever buy, whether it is on the list or not.

### The product list

- Each row shows the photo (or category icon), the unit ("per pack", or "per 300 g" when the product has a usual quantity) and, when auto-buy is on, its schedule ("1 pack every 15 days").
- The **Shop** filter at the top shows only the products sold at one shop, or at all shops nearby ("Shops within xx km", the default), or **All shops**. It starts on the shop you're in, like the List tab. Searching always looks through all products.
- The cart button on the right puts the product's **usual quantity** on the shopping list (1 unless you set another, e.g. 300 g), and **+ / -** add or remove that much. Going below it takes the product off the list. Tap the number to type it instead. Up to 9999; units marked "Quantities with decimals" also take quantities like 1.5 or 0.25. For units marked "Quantities only typed in" (e.g. grams), the cart opens the popup to type the quantity straight away and only the number is shown, without + / -; tap it to change it.
- A red **Missing: ...** line flags products without a shop, unit or category.
- **Sort** by category (collapsible headers with a count, plus a fold/unfold-all button) or by name.
- **Search** (magnifier) matches name, barcode, category, unit and shop names, ignoring capitals and accents. Several words narrow the search: "cactus milk" finds milk sold at Cactus.

### The product page

Tapping a product opens its page in read mode: photo, an "On the shopping list" counter, category, unit, usual quantity, the auto-buy schedule with the next date, barcode, the shops that sell it, the **Health** section (see Health watch), and an **Open link** button. The pencil opens the edit page. Tap the photo to see it full screen: pinch to zoom, double tap to zoom in on a spot (and again to zoom back out), and close it with the round back button or by pulling the photo down. Swiping down closes the page too, but only if the page was already at the top when you started; scrolling up to the top just stops there.

### Adding and editing

The **+** button adds a product. Fields:

| Field | Notes |
| --- | --- |
| Barcode (EAN) | Scan or type it, then **Look up** in Open Food Facts (and its sister databases for cosmetics, pet food and other products) |
| Photo | **Take photo** with the camera, or pick one from the phone |
| Name | Required |
| Category | Your own categories, each with an icon |
| Unit | Bottle, pack, kg ... your own list. In Settings > Catalog > Units, tick "Quantities with decimals (e.g. 1.5)" for units like kg or l; others stay whole numbers. A unit's **Short name** (up to 3 characters, e.g. kg, pc) is shown next to quantities on the list. Tick "Quantities only typed in" for units where + / - make little sense (e.g. grams) |
| Usual quantity | What the cart button puts on the list and + / - add or remove, e.g. 300 g of meat. 1 by default |
| Auto-buy | See below |
| Web link | For products bought online |
| Available at | Pick a shop in the dropdown (nearest first) and tap **+**; repeat for every shop that sells it. The bin removes a shop |
| Health | Sugars, salt, fat, saturated fat, drink, allergens, traces, additives. Filled in by the lookup; fill in or correct by hand (see Health watch) |

For a new product, a barcode lookup fills empty fields straight away, and a popup lists the fields that already hold something different. For a product that already exists, the popup lists every change, health data included, with its old and new value (empty fields show "–"). Fields you changed by hand start unticked, the others ticked. Cancel keeps your values; the barcode itself is always kept. For products with a barcode, values you changed by hand are shown in the accent colour with a small pen-scribble mark (photos get a thin frame), on the edit page and the product page; a note "entered manually" at the bottom explains the mark. Products whose barcode Open Food Facts doesn't know get no marks; their page says "Not in Open Food Facts" under the barcode, and the weekly refresh keeps checking. Taking a value from Open Food Facts again removes the mark.

Photos are scaled to at most 1024 px and saved as JPEG, so they take little space. Nothing is saved until you tap the checkmark; going back with unsaved changes asks whether to discard them (also on the shop, loyalty card and backup destination pages). The bin icon deletes the product and returns to the list.

### Auto-buy

Auto-buy puts a product on the list on a schedule, for example a sensor every 15 days.

- Set **every** (a number), the **period** (days, weeks, months, years), the **quantity** each time and the **next buy date**.
- On that date the product goes on the list. The following date is the previous date plus the period, whenever you actually bought it.
- If it is still on the list at the next date, the quantity adds up.
- Change the next date to realign the schedule, for example after replacing something early.

## Shops

A shop has a name, an address, a position on the map and a zone around it. The zone drives alerts, picking the shop you are in, and clearing on leave.

### The shop list

- Each row shows the address and how far away the shop is (straight line). A crossed-out pin means the shop has no position yet.
- **Sort** by distance (default), name or address.
- **Search** matches name and address.

### Adding and editing a shop

1. Tap **+** (or the pencil on a shop's page).
2. Use **Find shop on OpenStreetMap**: type a name to search around you, or tap the location button for shops near you. Picking a result fills in name, address and position.
3. Or fill them in by hand: type the address, or tap the map where the shop is (it opens on your position, or on the default map area from the settings), then drag the centre dot to the entrance.
4. Set the zone: drag the range handle on the map or use the slider (30 to 2000 m, default 150 m).
5. Optionally write a **Note**, such as opening hours or a phone number. When this shop is picked on the List, an (i) button at the top shows the note.
6. Optionally pick the shop's **Loyalty card**. **Show card while I'm here** switches on by itself when you pick one; switch it off if you don't want it (see Loyalty cards).
7. Optionally add a photo (take one or pick one) and switch **Notify** off for shops you don't want alerts from.
8. Tap the checkmark to save.

The maps show your position as a blue dot, inside a light blue circle as big as the position's precision. The button in the bottom right corner moves the map to your position.

The map has a full-screen button. The bin icon deletes the shop and returns to the list; products stay, they just lose that shop.

### The shop page

Tapping a shop opens its page: photo, the note, address, distance, a map (tap it to navigate there with any maps app), and whether alerts are on with the zone size. Tap the photo to see it full screen: pinch to zoom, double tap to zoom in on a spot (and again to zoom back out), and close it with the round back button or by pulling the photo down. Swiping down closes the page too, but only if the page was already at the top when you started; scrolling up to the top just stops there.

If the shop has a loyalty card, the page shows it with its barcode and number (tap it to show the card full screen), and whether the card is shown in the zone.

**Products at this shop** opens the Products tab filtered on that shop, with its + / - buttons. Use it at home to fill the list before going there.

## Shop alerts

When you enter a shop's zone and that shop sells something on your list, Shopp-y shows "x items to buy" for it. Tapping the alert opens the list on that shop.

- Alerts need location **all the time** and notifications allowed. **Settings > Shopping** shows both and takes you to the right Android screen. If something is missing, that page's summary in Settings says **Shop alerts don't work**, and the List shows a line about it: tap it to fix it, or close it if you don't want alerts. The same happens if location is switched off on the phone.
- Each shop has its own notification channel, so you can set its sound and importance in Android (**Settings > Shopping > Shop alerts > Sound and importance per shop**).
- A shop with **Notify** switched off never alerts.
- **Show alert only while in the zone** (on by default) removes the alert when you leave, or when nothing is left to buy there. Off: the alert stays until you swipe it away.
- **Bring back the alert if swiped away** (on, only with the setting above) and **Bring back the loyalty card if swiped away** (on): newer Android versions let you swipe any notification away. With these on, an alert or card swiped away by mistake reappears straight away while you're still in the shop. The app first checks your position: if you've already left, the alert and card go away as if you'd left the zone. When you change a shop's position or range, the app also checks where you are: outside the new zone its alert and card go away, inside they appear. While in the zone, tapping the alert opens the list and leaves the alert in place.
- **Clear when leaving a shop** removes that shop's picked-up items as you walk out.

Alerts are only as precise as the phone's location: give a shop a zone of at least 100 to 150 m.

## Loyalty cards

Keep your loyalty cards in Shopp-y and show them at the checkout without digging through your wallet.

### Adding a card

1. Open **Settings > Catalog > Loyalty cards** and tap **+**.
2. Give the card a name (for example the shop chain).
3. Tap the scan button in **Card number** and point the camera at the card's barcode. The number and the barcode type are filled in for you. You can also type the number and pick the **Barcode type** printed on the card (EAN-13 when unsure); a preview shows the barcode as it will appear.
4. Optionally add a photo of the card, and pick its **Colour** (a ready-made colour or **Custom…**). When the photo shows the barcode, the app reads it: an empty card number is filled in, and a different one is offered with **Use**.
5. Tap the checkmark to save.

### Using a card in shops

On a shop's edit page, pick the card under **Loyalty card**. Several shops can share the same card, so all shops of a chain use one card.

- **On the list:** when one shop is picked in the shop dropdown and it has a card, a card button appears at the top. It shows the card full screen, drawn like a real card in its colour on a black background, always in landscape (either way round). The barcode and number sit on a white panel. Tap the card to turn it over to its photo, if it has one. Pull it towards the round back button to close it. The screen goes to full brightness and stays on, so the checkout scanner can read it.
- **Show card while I'm here:** a notification with the card's barcode stays while you are in the shop's zone and goes away when you leave. Tap it to open the card full screen. This works even when the shop's product alerts are switched off. It needs the same permissions as shop alerts, and only appears when you walk into the zone.
- All card notifications share one notification channel, **Loyalty cards**, so you can set them up in Android in one place.

Deleting a card takes it off every shop that used it. Cards and their photos are part of the backups.

## Health watch

Health watch warns you when a product has something you want to avoid: too much sugar or salt, an allergen or an additive. It is meant for people with diabetes, allergies or other dietary needs. Everything is off until you switch it on in **Settings > Health watch**.

> **Important:** Health watch is a convenience, not a safety tool. All health data (nutrition values, allergens, traces and additives) comes from Open Food Facts, an open database filled in by volunteers. It can be missing, out of date or wrong, and every warning the app gives is based on it. A missing warning never means a product is safe. Shopp-y is not medical advice and doesn't replace the label, your doctor or your dietitian. The app is provided as is, without any warranty, and its authors accept no liability for decisions made with it.

When you switch the first thing on (also after everything was off), Shopp-y shows this text and asks you to tap **I understand**.

### What it can watch

| What | Options |
| --- | --- |
| Sugars, salt, fat, saturated fat | Switch one on, then pick **Warn if**: Contains any, Moderate or high, High (the default), or More than a number of grams per 100 g |
| Allergens | Tick any of the 14 allergens that EU labels must show. **Also warn about traces** (on by default) also warns when a ticked allergen is only listed as "may contain traces of" |
| Additives | Tick common ones (colourings, preservatives, sweeteners ...) or type other E numbers, like E330. E150 covers E150a to E150d |

Low, moderate and high follow the UK "traffic light" values, which Open Food Facts uses too. For sugar: low up to 5 g, high above 22.5 g per 100 g. Drinks use half these limits, per 100 ml.

### When it warns

- When you put a product on the list (from 0 with the **+** button), and when you tick it off or scan it in the shop. A popup lists the warnings: **Continue anyway** goes ahead, **Cancel** stops.
- **Warn when** chooses where this happens: saving a new product, putting a product on the list, and picking one up (tap or scan). All three are on by default.
- Products with a warning show a small red warning sign in the List and Products tabs.
- The product page has a **Health** section with what is known: nutrients with their rating, allergens, traces and additives. What you watch is shown first, in red.

### Where the data comes from

Health data comes from Open Food Facts when you look up a barcode. Volunteers fill it in, so it can be missing or wrong. "Not known" means nobody filled it in, not that the product is safe. Shopp-y is no medical advice: always check the label.

If Open Food Facts doesn't know a product, open **Health** at the bottom of its edit page and fill in the values or allergens yourself.

### Keeping it up to date

**Refresh product data** (every week by default, every day, or off) updates products that have a barcode from Open Food Facts, on Wi-Fi only. It updates the name, photo, link and health data, but never a field you changed by hand. **Refresh now** does it right away, on any connection, and shows how far along it is.

Pick the **Day** (for weekly) and the **Time** it runs, Sunday at 02:00 by default. If the phone isn't on Wi-Fi then, it runs as soon as it is. The date and time of the last refresh are shown underneath. With **Sync** set to "Also on mobile data", it doesn't wait for Wi-Fi (charges may apply).

To refresh one product now, tap the magnifier next to its barcode on the edit page. Each change is listed with its old and new value; fields you changed by hand start unticked.

Names, photos and links of products created before Health watch existed count as changed by hand.

When nothing is switched on in Health watch, the Health sections on the product and edit pages are hidden. The health data stays stored and keeps being refreshed, so it is all there again as soon as you switch something on.

## Settings

The Settings tab is a short menu. Each entry shows what is set and opens its own page:

| Page | Setting | Default |
| --- | --- | --- |
| Display | Light, dark, black, or follow system | Follow system |
| Display | When the system is dark, use: dark or black (only with follow system) | Dark |
| Display | Orientation: auto-rotate, portrait, landscape 90°, landscape 270° | Auto-rotate |
| Display | Date format: automatic (by language; Luxembourgish uses DD/MM/YYYY), DD/MM/YYYY, DD.MM.YYYY, YYYY-MM-DD, MM/DD/YYYY | Automatic |
| Display | Colors from wallpaper (Android 12+) | Off |
| Display | Accent colour: a ready-made colour or **Custom…** (hidden while colors from wallpaper is on) | Orange |
| Display | English, French, German, Luxembourgish, Italian, or follow system | Follow system |
| Display | Starting sort of the List, Products and Shops tabs; grouped views start expanded or collapsed | Category, Grouped (expanded), Distance |
| Health watch | What to be warned about, and how often product data is refreshed (see Health watch) | All off, refresh weekly |
| Catalog | Categories (name + icon), Units and Loyalty cards | |
| Shopping | Clear crossed-out items daily, at a time you pick (tap the row) | On, 04:00 |
| Shopping | Clear when leaving a shop | On |
| Shopping | Nearby shops: the distance for "Shops within xx km" | 10 km |
| Shopping | Location and notification permissions, sound and importance per shop | |
| Shopping | Show alert only while in the zone | On |
| Shopping | Bring back the alert / the loyalty card if swiped away | On |
| Shopping | Default map area: where maps open when your position isn't known (move and zoom, then Save) | Not set (whole world) |
| App lock | Ask for your finger, face or the phone's PIN, and how soon to lock again (see App lock) | Off |
| Backups | Destinations, schedule, restore (see Backups) | |
| Updates & about | Check for updates daily, Check now, Install | On |
| Updates & about | Show the guided tour, User manual, About Shopp-y | |

All settings are saved in backups, and so are the backup destinations, but their passwords only if you encrypt the backups.

### App lock

With **Lock the app**, Shopp-y only opens with your finger, your face or the phone's PIN, as Android asks for them. When you leave the app, it locks again after the time you choose, 1 minute at first. What you were typing is still there after unlocking. The list of recent apps shows no picture of it either (before Android 13, that also means no screenshots). The phone needs a screen lock of its own for this. Shop alerts and loyalty card notifications keep working without unlocking, the card's barcode included. Tapping one opens the app, so that asks first.

## Backups and restore

Each backup is one zip file named `shoppy-YYYYMMDD-HHMMSS.zip` (`shoppy-auto-YYYYMMDD-HHMMSS.zip` when made after a change). It holds a readable YAML file (`shoppy.yaml`) with all products, shops, categories, units, list state, auto-buy and settings (including language and the update switch) and your backup destinations, plus an `images/` folder with every photo.

### Destinations

Add as many as you like in **Settings > Backups > Add destination**; every backup goes to all of them.

| Type | What you enter |
| --- | --- |
| Folder on this phone | Pick a folder (phone, SD card, or a folder another app syncs, e.g. Syncthing) |
| Nextcloud / WebDAV | Server address, user name, an app password (Nextcloud: Settings > Security), optional path (e.g. `/backups/Shopp-y`) |
| Network share (SMB) | Server name or IP, share, optional path (e.g. `/backups/Shopp-y`), user name, password, optional domain |
| SFTP server | Server, port (22), optional path (e.g. `/backups/Shopp-y`), user name, password. The server's fingerprint is trusted the first time and checked afterwards |

**Test connection** checks a destination before you rely on it. Passwords are encrypted with the phone's secure storage and are only part of a backup if you encrypt it (see below). An unencrypted one still shows a destination's server address and user name to whoever opens it.

### Encryption

By default, anyone who gets a backup file can read it. Switch on **Settings > Backups > Encrypt backups** and choose a password (at least 8 characters, typed twice), and new backups can only be opened with it. Their names end in `.zip.age`. The passwords of your destinations are then included, so on a new phone you only need this one.

**Write the password down somewhere safe.** Without it, nobody can open your backups, not even you. If you change it, older backups keep the password they were made with. Backups made before you switched encryption on stay unencrypted until newer ones push them out.

An encrypted backup also opens on a computer, without Shopp-y, with the free tool [age](https://age-encryption.org): `age -d -o backup.zip shoppy-….zip.age`.

### When backups run

- **Daily backup** at a time you pick (default 03:00).
- **Back up after changes**: a few minutes after you change something (default on).
- **Back up now** any time.
- **Daily backups to keep** (default 10) and **Backups after changes to keep** (default 5): each kind is counted on its own, so a day with many changes never pushes out your daily backups. Older ones are deleted in each destination. "Back up now" counts as a daily backup.

When a server can't be reached, the app tries again 3 times over about 2 hours. If an automatic backup still fails, you get a notification that says where and why; tap it to open the backups. The Settings summary then shows "Failed" with the destination, until a backup there works again.

In the restore list, backups made after a change are marked "(after a change)".

Every backup is checked like a restore would, without changing anything: everything in the app must be in the backup, nothing more, and every product, shop, setting and photo must be identical. Then the app fetches the file back from each destination: it has to be exactly the same. If so, the destination shows "checked ✓" next to the time (also in the Settings summary). If not, the backup counts as failed and says what differs, e.g. "Check failed: Products: 2 missing".

The **Destination** field at the top of a destination shows the full path where its backups go. Each destination shows when its last daily backup and its last backup after changes worked, or why the last one failed. In a destination you can tick which automatic backups go there: **Daily backup** and/or **Back up after changes** (both on by default), for example only nightly backups for a home server that is out of reach during the day. **Back up now** goes where daily backups go (to every active destination if none has Daily backup ticked).

For network destinations (Nextcloud, SMB, SFTP), each ticked kind has a **Connection** choice: **Mobile data, even when roaming**, **Mobile data, not when roaming** (default) or **Wi-Fi only**. For example nightly backups even when roaming, but backups after changes only without roaming. When a backup comes due and the connection isn't allowed, that destination waits and backs up by itself as soon as it is, with the newest data; only the newest one waits. Meanwhile the destination shows "waiting for Wi-Fi" or similar. Local folders back up straight away. **Back up now** ignores these choices.

### Restoring

**Restore** lists the backups found in a destination, or lets you pick **A file...** anywhere on the phone. Encrypted backups show a lock in the list; for these, the app uses your current password or asks for the one they were made with. The backup is checked first; then all current products, shops, categories, units, photos and settings are replaced by it. Backup destinations already set up on the device stay as they are; the ones missing are added, switched off. From an encrypted backup they come with their password, so just switch them on. Otherwise tap one to enter its password; local folders always have to be chosen again. On a second device, only switch them on if you want it to back up there too: devices sharing one folder also delete each other's older backups. Android's permissions aren't in a backup: if your shops use alerts and something is missing on this device, Shopp-y says so after the restore and takes you to the right page.

## Tips

- **Fill the list at home** from a shop's page (**Products at this shop**) or from the Products tab with the + buttons.
- **Shops far away** (for example abroad) stay out of everyday view: the list starts on "Shops within xx km". Pick **All shops** to see them anyway.
- **New product in the shop:** scan it from the List tab. Shopp-y creates it with the barcode, Open Food Facts details and the shop you're in already filled in.
- **Unplanned buy:** scan it from the List tab and it is added already picked up, with an offer to link the shop you're in.
- **Find incomplete products** by the red **Missing** line in the Products tab, or search for them.
- **Moving to a new phone:** install Shopp-y, restore the latest backup with **A file...**, then switch the backup destinations on again (see Restoring).
- **After a crash:** the next time Shopp-y starts, it shows what went wrong. Tap **Copy** and send the details along, so the problem can be fixed. Nothing is sent by itself.
