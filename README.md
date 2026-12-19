# AveFold

AveFold is [Ashutosh Dubey’s](https://github.com/AshutoshDubey007) personal portfolio. It introduces his work as a full stack developer, groups 35 technical skills into five categories, and presents four projects on an interactive timeline.

The entire site lives in [index.html](index.html). It uses HTML, CSS, and vanilla JavaScript, with inline SVG icons and embedded preview images. You can browse the portfolio offline without installing dependencies or starting a server.

## Run locally

Download the repository as a ZIP and extract it, or clone it with Git.

```sh
git clone https://github.com/AshutoshDubey007/AveFold.git
cd AveFold
```

Open **index.html** in a modern browser. External project and social links require an internet connection.

## Featured projects

| Project | What it does | Links |
| --- | --- | --- |
| Ryven | Tracks strength workouts, hydration, and training progress. | [Source](https://github.com/AshutoshDubey007/IronPulse) · [Website](https://iron-pulse-three-omega.vercel.app) · [Google Play](https://play.google.com/store/apps/details?id=com.ironpulse.myapp&hl=en_IN) |
| WrappiZ | Turns Instagram Reels activity into personal statistics and recaps on Android. | [Source](https://github.com/AshutoshDubey007/Reelwrapp) |
| DevKit | Helps developers find verified Next.js starter templates and integration kits. | [Source](https://github.com/AshutoshDubey007/Dev_Kit) |
| Stalker | Brings stock charts, price alerts, and AI insights together in one dashboard. | [Source](https://github.com/AshutoshDubey007/Signalist-Stalker) |

## How the portfolio works

- **Navigation** — A sticky menu links to About, Skills, Projects, and Contact. The footer includes a shortcut back to the top.
- **Project timeline** — Projects alternate around a central line on desktop. At 800 pixels wide or less, the line moves left and the projects stack in one column. The line fills as you scroll, and the active project’s marker glows.
- **Theme** — The page starts with your system color preference and remembers your selection in `localStorage` when available.
- **Motion** — The intro, scroll reveals, and project transitions respect the device’s reduced-motion setting.

## Update the portfolio

Edit [index.html](index.html) and refresh the browser to see your changes.

| To change | Find in the file |
| --- | --- |
| Name, role, and bio | `<header>` and `id="about"` |
| Skill categories | `class="skill-group"` inside `id="skills"` |
| Project entries | Each `class="moment"` inside `id="projects"` |
| Light and dark colors | CSS variables in `:root` and `:root.dark` |

To add a project, copy one complete `.moment` block and update its heading, description, links, preview image, and alt text. The timeline picks up the new entry automatically. Use an embedded image if you want to keep the portfolio in a single file.
