# Making the map more accurate

The map starts from OpenStreetMap, which has gaps on campus: a building not drawn, a shop in the wrong spot, a name swapped, a storey count guessed. People who know the campus are what fix it.

## How fixes come in

1. **On the map:** "Help map the campus" asks what's missing or wrong, with a pin on the map, and takes photos.
2. **Issues** in this repo, or a pull request ([CONTRIBUTING.md](https://github.com/klunhao/iisc-campus-map/blob/main/CONTRIBUTING.md)).
3. Each fix is checked, then written to `campuses/iisc/overrides.json` **with its source**. Nothing is invented or moved without evidence.
4. Fixes that belong in OpenStreetMap too are listed in [`upstream.md`](https://github.com/klunhao/iisc-campus-map/blob/main/campuses/iisc/upstream.md), for a person to send.

## What makes a good fix

- Say how you know: you were there, a photo, a sign, a page of the institute.
- Don't copy from the official IISc maps or Google Maps: their content isn't openly licensed.
- Photos must be yours or openly licensed (CC0, CC BY, CC BY-SA).

## Better buildings (planned)

- [#1](https://github.com/klunhao/iisc-campus-map/issues/1) street-level photos → storeys, roofs, materials, facades, so ordinary buildings look like themselves.
- [#2](https://github.com/klunhao/iisc-campus-map/issues/2) floor plans → indoor models.
