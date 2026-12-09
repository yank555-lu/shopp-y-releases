# Shopp-y user manual

Shopp-y keeps your products, the shops that sell them and one shopping list, and tells you when you are near a shop with something to buy. Everything stays on your phone and in the backup places you choose.

Other languages: [Deutsch](manual.de.md) · [Français](manual.fr.md) · [Italiano](manual.it.md) · [Lëtzebuergesch](manual.lb.md)

## Getting started

### Installing and updating

Shopp-y is not on the Play Store. Install the APK from the latest release on the [releases page](https://github.com/yank555-lu/shopp-y-releases/releases/latest). Android asks once to allow installing apps from that source.

After that, the app updates itself. It looks for a new version when you open it (at most every 3 hours) and once a day. A notification appears once per new version; tapping it opens **Settings > Updates**, where you download and install it. You can also check by hand there, or switch the check off.

### First start

A short guided tour (7 pages) explains the main ideas: shops, products, the list, auto-buy, alerts and backups. You can rerun it any time from **Settings > About > Show the guided tour**. This manual opens from **Settings > About > User manual**.

### The four tabs

| Tab | What it is for |
| --- | --- |
| List | What to buy, ticked off as you go |
| Products | Everything you buy, with photo, unit, category, shops, barcode and auto-buy |
| Shops | Where you buy, with position and alert zone |
| Settings | Look and feel, list behaviour, alerts, catalog, backups, updates |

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

When the list opens, it picks the shop whose zone you are standing in. Otherwise it picks "Shops within xx km" when your position is known, and "All shops" when it isn't. Opening the list from a shop alert shows that shop. Products with no shop appear only under "All shops".

### Ticking things off

- **Tap** an item (or its checkbox) to mark it picked up. If more than one is left, Shopp-y asks how many you took, with a "keep the rest on the list" box (on by default).
- **Tap a picked-up item** to put it back on the to-buy part.
- **Long-press** an item to open the product.
- A product picked up in one shop is picked up everywhere.
- The link button on the right opens the product's web link, if it has one.

### Scanning to tick off

The scan button (bottom right) reads a barcode with the camera. It searches the whole list, whichever shop is selected.

| You scan | What happens |
| --- | --- |
| A product on the list | Ticked off, same as tapping it |
| A product already picked up | A short message says so |
| A product you have, not on the list | A popup asks how many you took and adds it already picked up. If you are in a shop's zone that doesn't sell it yet, "Also sold at (shop)" is offered (checked) |
| An unknown barcode | Offers to create a new product with the barcode filled in, looked up in Open Food Facts, and the shop you are in already ticked |

### Sorting and grouping

The sort button offers **Category**, **Grouped by category** and **Name**. Grouped shows collapsible category headers with a count; the fold/unfold-all button appears in the top bar in that mode. The starting choice is set in **Settings > Default sort order**; a choice made on the tab holds until the app is closed.

### Clearing picked-up items

Picked-up items are removed from the list (the products stay in your catalog):

- at a set time each day (Settings, default 04:00),
- when you leave a shop's zone (Settings, needs location all the time),
- or at once with the clear button in the top bar.

## Products

The Products tab is your catalog: everything you ever buy, whether it is on the list or not.

### The product list

- Each row shows the photo (or category icon), the unit ("per pack") and, when auto-buy is on, its schedule ("1 pack every 15 days").
- The **+ / -** buttons on the right put a product on the shopping list and set how many.
- A red **Missing: ...** line flags products without a shop, unit or category.
- **Sort** by category (collapsible headers with a count, plus a fold/unfold-all button) or by name.
- **Search** (magnifier) matches name, barcode, category, unit and shop names, ignoring capitals and accents. Several words narrow the search: "cactus milk" finds milk sold at Cactus.

### The product page

Tapping a product opens its page in read mode: photo, an "On the shopping list" counter, category, unit, barcode, the shops that sell it, the auto-buy schedule with the next date, and an **Open link** button. The pencil opens the edit page.

### Adding and editing

The **+** button adds a product. Fields:

| Field | Notes |
| --- | --- |
| Barcode (EAN) | Scan or type it, then **Look up** in Open Food Facts (and its sister databases for cosmetics, pet food and other products) |
| Photo | **Take photo** with the camera, or pick one from the phone |
| Name | Required |
| Category | Your own categories, each with an icon |
| Unit | Bottle, pack, kg ... your own list |
| Web link | For products bought online |
| Available at | Tick every shop that sells it |
| Auto-buy | See below |

A barcode lookup fills empty fields straight away. If name, photo or link already hold something, a popup asks which to overwrite (all checked by default). Cancel keeps your values; the barcode itself is always kept.

Photos are scaled to at most 1024 px and saved as JPEG, so they take little space. Nothing is saved until you tap the checkmark. The bin icon deletes the product and returns to the list.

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
3. Or fill them in by hand: type the address, then drag the centre dot on the map to the entrance.
4. Set the zone: drag the range handle on the map or use the slider (30 to 2000 m, default 150 m).
5. Optionally add a photo (take one or pick one) and switch **Notify** off for shops you don't want alerts from.
6. Tap the checkmark to save.

The map has a full-screen button. The bin icon deletes the shop and returns to the list; products stay, they just lose that shop.

### The shop page

Tapping a shop opens its page: photo, address, distance, a map (tap it to navigate there with any maps app), and whether alerts are on with the zone size.

**Products at this shop** lists everything that shop sells, grouped by category like the Products tab, with + / - buttons. Use it at home to fill the list before going there.

## Shop alerts

When you enter a shop's zone and that shop sells something on your list, Shopp-y shows "x items to buy" for it. Tapping the alert opens the list on that shop.

- Alerts need location **all the time** and notifications allowed. **Settings > Shop alerts** shows both and takes you to the right Android screen.
- Each shop has its own notification channel, so you can set its sound and importance in Android (**Settings > Shop alerts > Sound and importance per shop**).
- A shop with **Notify** switched off never alerts.
- **Show alert only while in the zone** (on by default) removes the alert when you leave, or when nothing is left to buy there. Off: the alert stays until you swipe it away.
- **Clear when leaving a shop** removes that shop's picked-up items as you walk out.

Alerts are only as precise as the phone's location: give a shop a zone of at least 100 to 150 m.

## Settings

| Section | Setting | Default |
| --- | --- | --- |
| Theme | Light, dark, black, or follow system | Follow system |
| Theme | When the system is dark, use: dark or black (only with follow system) | Dark |
| Theme | Orientation: auto-rotate, portrait, landscape 90°, landscape 270° | Auto-rotate |
| Theme | Colors from wallpaper (Android 12+) | Off |
| Language | English, French, German, Luxembourgish, Italian, or follow system (Android 13+) | Follow system |
| Shopping list | Clear crossed-out items daily, at a time you pick (tap the row) | On, 04:00 |
| Shopping list | Clear when leaving a shop | On |
| Shopping list | Nearby shops: the distance for "Shops within xx km" | 10 km |
| Default sort order | Starting sort of the List, Products and Shops tabs | Category, Category, Distance |
| Shop alerts | Location and notification permissions, sound and importance per shop | |
| Shop alerts | Show alert only while in the zone | On |
| Catalog | Categories (name + icon) and Units | |
| Backups | Destinations, schedule, restore (see Backups) | |
| Updates | Check for updates daily, Check now, Install | On |
| About | Show the guided tour, User manual, About Shopp-y | |

All settings are saved in backups, except the backup destinations themselves.

## Backups and restore

Each backup is one zip file named `shoppy-YYYYMMDD-HHMMSS.zip`. It holds a readable YAML file (`shoppy.yaml`) with all products, shops, categories, units, list state, auto-buy and settings (including language and the update switch), plus an `images/` folder with every photo.

### Destinations

Add as many as you like in **Settings > Backups > Add destination**; every backup goes to all of them.

| Type | What you enter |
| --- | --- |
| Folder on this phone | Pick a folder (phone, SD card, or a folder another app syncs, e.g. Syncthing) |
| Nextcloud / WebDAV | Server address, user name, an app password (Nextcloud: Settings > Security), optional folder |
| Network share (SMB) | Server name or IP, share, optional folder, user name, password, optional domain |
| SFTP server | Server, port (22), optional folder, user name, password. The server's fingerprint is trusted the first time and checked afterwards |

**Test connection** checks a destination before you rely on it. Passwords are encrypted with the phone's secure storage and are not part of the backup, so on a new phone you set destinations up again.

### When backups run

- **Daily backup** at a time you pick (default 03:00).
- **Back up after changes**: a few minutes after you change something (default on).
- **Back up now** any time.
- **Backups to keep** (default 10): older ones are deleted in each destination.

Each destination shows when its last backup worked, or why it failed.

### Restoring

**Restore** lists the backups found in a destination, or lets you pick **A file...** anywhere on the phone. The backup is checked first; then all current products, shops, categories, units, photos and settings are replaced by it. Backup destinations stay as they are.

## Tips

- **Fill the list at home** from a shop's page (**Products at this shop**) or from the Products tab with the + buttons.
- **Shops far away** (for example abroad) stay out of everyday view: the list starts on "Shops within xx km". Pick **All shops** to see them anyway.
- **New product in the shop:** scan it from the List tab. Shopp-y creates it with the barcode, Open Food Facts details and the shop you're in already filled in.
- **Unplanned buy:** scan it from the List tab and it is added already picked up, with an offer to link the shop you're in.
- **Find incomplete products** by the red **Missing** line in the Products tab, or search for them.
- **Moving to a new phone:** install Shopp-y, restore the latest backup with **A file...**, then add your backup destinations again.
