# Ison ecosystem live checks

Read-only browser checks run twice daily (and on changes to the workflow).

## Coverage

- Chris's Basement and Jim & Amy's Garage: dashboard rendering, ticker, weather, NBA filter, Fun Zone, Daily Line, Game Day.
- Game Room: active game links, original and Ison Retro Arcade, Party Games, retained prototype and Family Room, Bernie Bernie.
- Family Hub: synthetic calendar layout fixture, Living Scenes collection links, all four newer Search & Finds (artwork, start, zoom and hint), Ison Show 11 settings and briefing controls, matched tablet asset version, Screensaver Studio, Recipe Center and Trip Planner.

The Hub checks use a clean browser session, block other origins and non-read requests, and isolate live account frames. They do not sign in, approve devices, access private albums, retrieve Ring camera feeds, or change household information. External feed warnings distinguish unavailable provider data from broken navigation; no odds are invented.

The Firebase Hosting deployment additionally runs the Family Hub's source and unit checks, including TV/device pairing and Screensaver Studio permission regressions. Fire TV, Fire tablet, Dell touchscreen, Windows launcher, local network services and private authenticated calendar/album sessions still require actual device testing.

Keep the current game links, scene paths and version checks aligned when adding or moving features. A successful deployment alone is not proof that private services or physical devices work.
