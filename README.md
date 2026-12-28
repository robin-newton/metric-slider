# Metric slider
 
A slide-rule style unit converter that runs in a phone or desktop browser. Drag the strip past the red line, or type in either box, and see the other unit, a mental shortcut, and an everyday object of about that size.
 
## What it converts
 
| View | Metric side | Other side |
|---|---|---|
| Distance | nm to km | inches, feet, yards, miles, nautical miles, hands |
| Temperature | °C, K | °F |
| Weight | mg to metric tons | ounces, pounds, US tons, stone |
| Area | cm², m², ha, km² | sq in, sq ft, sq yd, acres, sq mi |
| Volume | mL, L, m³ | tsp, fl oz, cups, quarts, gallons, cu ft |
| Speed | m/s, km/h | mph, knots, ft/s |
| Frequency | Hz to THz | wavelength (radio/light, seawater, air), time per cycle, cycles per minute |
| Pressure | hPa, kPa, MPa | inHg, psi, atm |
| Biomass | g/m², kg/ha, t/ha | lb/acre, US tons/acre, oz/sq ft |
| Powers of ten | 10⁻¹⁵ to 10¹⁵ | written-out number, name, prefix |
 
The boxes accept `3.2e-5`, `3.2 × 10^-5` and `12,345`.
 
## Practice mode
 
Tap **Practice** in any view except Frequency. Questions alternate between two skills:
 
- **The arithmetic:** "30 meters is about how many feet?" An answer within 10% (3° for temperature) counts as right.
- **The picture:** "Which is closest to 39 ft?" Pick from up to four objects.
 
In Powers of ten, the arithmetic is how many times bigger one power is than another, and that answer must be exact.
 
After each answer, the strip slides to the right spot. Missed questions come back about three questions later. Scores are not saved.
 
## Put it online with GitHub Pages
 
1. Create a repository named `metric-slider`. On a free GitHub account it must be **public** for Pages to work.
2. Upload all five files to the top level, not inside a folder.
3. Open **Settings**, then **Pages**.
4. Under **Source**, choose **Deploy from a branch**.
5. Pick `main` and `/ (root)`, then **Save**.
6. Wait a minute or two, then open `https://YOUR-USERNAME.github.io/metric-slider/`.
 
Anyone with that address can open the page. Your numbers stay in your own browser.
 
## Add it to your phone
 
- **iPhone (Safari):** Share, then **Add to Home Screen**.
- **Android (Chrome):** menu, then **Add to Home screen** or **Install app**.
 
Open it once with a signal. After that it also works offline.
 
## Files
 
| File | Job |
|---|---|
| `index.html` | The whole app: layout, conversions and practice mode |
| `sw.js` | Saves a copy on the phone for offline use |
| `manifest.json` | Name, color and icon for the home screen |
| `icon.png` | Home screen icon |
| `README.md` | This page |
 
There is no build step. The only outside request is for a Google font, and the page works without it.
 
## Change it
 
Everything is in the script in `index.html`.
 
- **Add an object:** find the view in `CATS` and add a line to `refs` in this form: `[size in the base unit, 'short label', 'the full phrase']`. Base units are meters, °C, grams, m², mL, m/s, Hz, pascals and g/m². Keep the list in order of size.
 
  ```js
  [12, 'a school bus', 'the length of a school bus'],
  ```
 
- **Change practice amounts:** edit `ASK`. Each row is from-unit, to-unit, smallest amount, largest amount.
- **See an update on your phone:** open the app twice. The first visit shows the saved copy while the new one downloads.
 
## How accurate it is
 
- US units use their standard definitions, such as 1 in = 2.54 cm and 1 lb = 453.59237 g.
- Results normally show four significant figures, or more if you type more digits.
- Wavelengths use 299,792,458 m/s for light, about 1,500 m/s for sound in seawater, and 343 m/s for sound in air. Real sound speeds shift with temperature, and in seawater also with salinity and depth.
- Object sizes are **approximate**. Check any you plan to publish.
- These were checked against a source: [Rachel Carson Reserve area](https://deq.nc.gov/about/divisions/coastal-management/nc-coastal-reserve/reserve-sites/rachel-carson-reserve), [Matrice 350 RTK weight and wind limit](https://enterprise.dji.com/matrice-350-rtk/specs), [Zenmuse L2 weight](https://enterprise.dji.com/jp/mobile/zenmuse-l2/specs), and [NISAR orbit height and wavelength](https://nisar.jpl.nasa.gov/nisarmission).
- A temperature *change* converts differently from a reading. A 1.5 °C rise is a 2.7 °F rise, not 34.7 °F.
 
Built with Claude.
 
