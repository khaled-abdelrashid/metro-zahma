# Metro Zahma · زحمة المترو

How crowded will the Cairo Metro be, and when should you leave? Pick your stations and Metro Zahma gives you a rough answer, in Egyptian Arabic or English. *Zahma* (زحمة) is Egyptian Arabic for crowded.

**Try it:** https://khaled-abdelrashid.github.io/metro-zahma/ (it opens in Arabic, so add `#en` for English)

This is a prototype. It isn't run by the metro, and it doesn't show live crowds.

## What you can do with it

- Search all 84 stations in Arabic or English.
- See a train carriage fill up to match the hour you're leaving.
- Get a better time to leave, but only if the ride would feel different.
- See where to change, which direction to take and the most crowded part of the trip.
- Explore the whole network on a map. Slide the time and the crowds grow and shrink.

## Where the numbers come from

I couldn't find anyone publishing live crowd data for the Cairo Metro, so every crowd level is an estimate.

| Lines | Based on |
|---|---|
| 1 and 2 | Official daily entries and exits for each station, from the National Authority for Tunnels. **They're old: around 2005/06, before Line 3 opened** |
| 3 | Guesses, because I couldn't find counts for its stations |

The counts are for stations, so they can't tell you how full the train itself is.

```
crowd = time of day × station × rush direction × line
```

- **Time of day:** ordinary weekdays, Thursday nights, Fridays, Saturdays and Ramadan each get their own pattern. These are estimates, though the weekday morning and afternoon rush come out close to a 2002 household survey.
- **Station:** on Lines 1 and 2, the square root of the daily entries and exits, compared with the busiest station. Sadat and Al-Shohadaa get the top value, because about 580,000 changes a day between the two lines aren't in the station counts. Line 3 is a guess.
- **Rush direction:** stations far from downtown are busier in the morning, and downtown is busier in the afternoon. Trains heading downtown count as fuller in the morning.
- **Universities:** stations near them get busier when classes start and finish on weekdays.
- **Line:** Line 1 counts as the most crowded and Line 3 as the least.
- **Trips:** the average crowd at each stop when you'd get there, allowing 2 minutes a stop and 5 for each change. Both times are estimates.

Station order was checked against the Cairo governorate's list. Line colours follow the 2021 network map. The map is drawn from scratch and isn't to scale.

## Sources

- Station counts: [JICA, Preparatory Survey on Greater Cairo Metro Line No. 4, Final Report Vol. 2](https://openjicareport.jica.go.jp/pdf/12001707_03.pdf), pages 2-53 and 2-54
- 2002 survey: [JICA, Strategic Urban Development Master Plan Study, Final Report Vol. 4](https://openjicareport.jica.go.jp/pdf/11922895_03.pdf), pages 3-49 and 3-50
- Opening dates: [UrbanRail.Net](https://urbanrail.net/af/cairo/cairo.htm)
- Riders per line: National Authority for Tunnels, reported by EgyIn in April 2026

## Built with

One HTML file, plain JavaScript and SVG, no frameworks. The Rubik typeface ([SIL Open Font License](OFL.txt)) is built in, so the page makes no outside requests.
