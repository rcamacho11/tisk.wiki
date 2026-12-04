# Tisk wiki

**A task manager that knows where your tasks are.** Pin each task to a real place. You can only check it off when you're actually there: within 50 meters of its pin, checked on the phone and again on the server.

<p align="center"><img src="https://raw.githubusercontent.com/rcamacho11/tisk/master/docs/assets/readme/screens.svg" alt="Four Tisk screens: task list, live map with friends and task zones, a Too far away dialog, and a dark profile" width="100%"></p>

Start with the [README](https://github.com/rcamacho11/tisk/blob/master/README.md) for screenshots, diagrams and setup. These pages go deeper.

| Page | What it covers |
|---|---|
| [Purpose](Purpose) | Purpose & Goals |
| [Architecture](Architecture) | Architecture Overview |
| [Frontend](Frontend) | Frontend Architecture |
| [Backend](Backend) | Backend Architecture |
| [Data Models](Data-Models) | Data Models & TypeScript Types |
| [Styling](Styling) | Styling & Theming |
| [Style Guide](Style-Guide) | Style Guide |
| [Running](Running) | Running Tisk with Expo |
| [Building](Building) | Building Tisk — APK & IPA |
| [Roadmap](Roadmap) | Roadmap & Known Gaps |
| [Known Bugs](Known-Bugs) | Known Bugs & Resolutions |

## Principles

- **Every task has a place.** A task can only be completed within 50 m of its pin.
- **Never trust the client.** The phone checks distance for an instant answer; the server recomputes it.
- **One edge function for every write.** Authorization rules live in `rapid-task`, one file to audit.
- **Battery first.** OS geofences do the reminding; low-accuracy polling is only a fallback.
- **Location sharing is opt-in.** The server refuses location writes while sharing is off.
