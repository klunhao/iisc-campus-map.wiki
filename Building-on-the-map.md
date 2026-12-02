# Building on the map

The map holds what stays put: buildings, names, uses, roads, photos. Projects on top add what people do there. Each keeps its own data, keyed by the map's place ids, so the map stays accurate and the projects stay simple.

## Ideas

| Project | For | What it adds on top |
| --- | --- | --- |
| **Visitor guide** | Open Day, parents, guests | Walks past the landmarks, where to eat, toilets, parking, gate timings, what each building is known for |
| **New student guide** | Freshers | Hostels, messes, departments, the library, health centre, bank and post, the bus, first-week errands as a route |
| **Clubs and activities** | Students | Each club at its place (Gymkhana, grounds, halls): what it does, when it meets, how to join |
| **Events** | Everyone | Talks, fests, sports meets and Open Day on the map, by time, with directions |
| **Food** | Everyone | Canteens and cafes with timings and what they serve |
| **Accessible routes** | Visitors, staff | Step-free paths and entrances |

## Adding your own data

Keep a file of your own, one entry per place id:

```json
{
  "w1319188526": { "club": "Football", "meets": "Weekdays 5–7 pm", "contact": "…" },
  "w93585381": { "tour": 1, "story": "The institute's first building, 1910s …" }
}
```

Show it on the map with a plugin ([[Using the map in your project]], "Embed the map"), or link to places with `?b=<id>`.

## What goes where

| It's about… | Goes to |
| --- | --- |
| A building or place itself: its name, use, storeys, a photo, a fix | **this repo** ([[Making the map more accurate]]) |
| What happens there: clubs, events, timings, tours | **your project** |
| Something every campus map could use: a tool, a view, a control | **[campus-map-engine](https://github.com/klunhao/campus-map-engine)** |

Building something on the map? Open an issue here so we can link it from this page.
