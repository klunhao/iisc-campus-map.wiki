# Using the map in your project

Three ways in, from no code to full control.

## 1. Link to it

Every place and view has a link. Put them in a page, a poster QR code, a WhatsApp message:

| Link | Opens |
| --- | --- |
| `?b=w93585381` | a building (here the Main Building), its card open |
| `?p=<id>` | a point, area or road |
| `?view=2d` / `?view=3d` | the 2D map or the 3D world |
| `?cam=Main%20Building` | the camera on a named place |
| `?time=19:30` | the 3D world at that time |
| `?ui=0` | the world alone, no buttons |

A place's id is in the address when you select it on the map.

## 2. Use the data

`campuses/iisc/campus.json` (built from OpenStreetMap plus hand-checked fixes), in **metres** from the campus centre (`x` east, `y` north; `meta.origin` gives the lat/lon):

| Key | What | Fields |
| --- | --- | --- |
| `buildings` (≈350) | every building | `id`, `name`, `short`, `aliases`, `kind`, `use` (`academic`, `office`, `hall`, `hostel`, `housing`, `food`, `amenity`, `bank`, `guest`, `club`, `sports`, `other`), `levels`, `height`, `footprint`, `centroid` |
| `pois` (≈220) | points: canteens, ATMs, toilets, gates, bus stops | `id`, `kind`, `name`, `at` |
| `areas` | grounds, gardens, ponds, woods | `id`, `kind`, `name`, `ring` |
| `roads` | roads and footpaths | `id`, `kind`, `name`, `width`, `line` |
| `boundary`, `trees`, `labels` | the outline, trees, map labels | |

Photos per place id: `campuses/iisc/photos.json`. The full schema is in the engine's `CONTRACT.md`.

**Ids are the link between your data and the map:** keep your own list keyed by these ids (`w…` buildings come from OpenStreetMap and stay stable).

## 3. Embed the map

Install the engine and this pack, and start the map in your page with your own plugins (a panel, markers, a layer):

```js
import { startCampusMap } from 'campus-map-engine/shell.js';
startCampusMap({ pack: 'node_modules/iisc-campus-map/campuses/iisc/', plugins: [myPlugin] });
```

Plugins get hooks for selection, view changes, the URL and Escape (listed at the top of the engine's `src/shell.js`). Details: the engine's README, "Using the map in another project".

## Credit and licence

Map data © OpenStreetMap contributors (ODbL): keep the credit visible. Code MIT. Each photo has its own licence and author, shown on its card.
