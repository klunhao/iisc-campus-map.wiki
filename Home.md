# IISc Campus Map

**The goal:** a good, illustrated 3D and 2D map of the IISc campus, accurate and open, that other projects can build on: a guide for visitors, a guide for new students, clubs and activities, events, whatever the campus needs. This repo looks after the map and its data; the projects on top bring their own.

**Live:** https://klunhao.github.io/iisc-campus-map/ (install it from there as an app)

![The campus in 3D](https://raw.githubusercontent.com/klunhao/iisc-campus-map/main/docs/screenshot.jpg)

## What's here

| | What it gives you |
| --- | --- |
| **The map** | The whole campus in 3D and 2D, at any time of day, with search, an info card per place, a map key by use, and links to any place or view. Runs on budget phones and installs as an app |
| **The data** | Every building, road, area, gate and point of interest with a stable id, a name, its use (academic, hostel, food, …) and its shape in metres: `campuses/iisc/campus.json` |
| **Photos** | Openly licensed photos per place, credited: `campuses/iisc/photos.json` |
| **The 3D world on its own** | The illustrated campus without buttons, for your own page (now: `?ui=0`; a 3D file for Blender and game engines is planned) |

All of it is drawn in code from OpenStreetMap: no image or model files, so anything can be restyled or reused.

## How it fits together

| Repo | Holds |
| --- | --- |
| [campus-map-engine](https://github.com/klunhao/campus-map-engine) | The code and tools that make a map like this for any campus |
| **iisc-campus-map** (this one) | IISc's data, photos, landmark models and look: the place to make the IISc map more accurate |
| Projects on top | Guides, clubs, events: your own repo, using the map and adding your own data ([[Building on the map]]) |

## Pages

- [[Using the map in your project]]: links, the data, embedding
- [[Building on the map]]: ideas (visitor guide, student guide, clubs and activities, events) and how to add your own data
- [[Making the map more accurate]]: how corrections, photos and fixes come in
- [[Roadmap]]
