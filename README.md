# AI Foundry – Interface wireframes

**Status: DRAFT for the group project manager.** CSI_6_ICT CW2 team project. This repo holds the clickable wireframes for the four core screens. The working Power Apps prototype is not built yet.

## Supervisor checklist

| # | Item | Status | Answer |
|---|---|---|---|
| 1 | GitHub link | Done | https://github.com/yusufsaidcs/ICTProjectWireframe |
| 2 | Live link to the app | Not started | No Power Apps app yet. To view the wireframes, download the HTML files in this repo and open them in a browser. |
| 3 | What it was built in | Partly | Wireframes: HTML, CSS and JavaScript with sample data. Planned build: Power Apps (canvas app) on a SharePoint list, with Power Automate for emails and Power BI for the dashboard. |
| 4 | Wireframes before and after | Done | Before: `ai-foundry-wireframes-v1.html`. After: `ai-foundry-wireframes-v2.html`. |
| 5 | Screenshots of each screen | Wireframes done | See the screenshots below (the PNG files in this repo). App screenshots to follow after the build. |
| 6 | User stories US01–US14 | Not started | Nothing built yet to test. A pass/fail table will be added after testing. |
| 7 | Test logins | Not applicable yet | Power Apps will use LSBU accounts. The app and SharePoint list will be shared with the supervisor once built. |
| 8 | Design choices | Draft | See below. |

## Screens

1. **Submit a request:** form for staff to describe a process, with validation and a confirmation screen.
2. **Triage scoring:** five weighted criteria give a score out of 100 and a priority band.
3. **Pipeline:** searchable, filterable list of requests with status and score.
4. **Benefits dashboard:** rolling benefits total, benefit by category and a delivered or pipeline toggle.

## Screenshots

| Screen | v1 (before) | v2 (after) |
|---|---|---|
| Submit a request | ![v1 submit](v1-submit.png) | ![v2 submit](v2-submit.png) |
| Triage scoring | ![v1 scoring](v1-scoring.png) | ![v2 scoring](v2-scoring.png) |
| Pipeline | ![v1 pipeline](v1-pipeline.png) | ![v2 pipeline](v2-pipeline.png) |
| Benefits | ![v1 benefits](v1-benefits.png) | ![v2 benefits](v2-benefits.png) |

## What changed from v1 to v2

- The submission form has three sections (about you, the problem, the impact), more fields, a file attachment box and a consent tick.
- Submitting shows a confirmation card with a reference number.
- The "What happens next" panel is larger and shown as a four-step timeline.
- The page has a hero banner and softer styling. The other three screens are unchanged.

## Design choices (draft)

- **Layout:** one top navigation in the order of the request journey (submit, score, pipeline, benefits). Cards with generous spacing keep each task separate.
- **Colour:** navy for trust, teal for progress and actions, off-white background to reduce glare. Green, amber and red are used only for status.
- **Usability:** labelled fields with inline errors, sliders for scoring with a live total, status pills, and a responsive layout with a dark mode.

## Use of generative AI

The wireframe HTML files in this repo were generated with Claude (Anthropic) from my instructions and the project brief, then reviewed by me. This is declared in the team's Originality and Use of Generative AI Statement. All data is sample data only.

## Still to do

- [ ] Build the Power Apps prototype on the SharePoint list
- [ ] Add the Power Automate email flow
- [ ] Build the benefits dashboard in Power BI
- [ ] Share the app and list with the supervisor and add the live link here
- [ ] Test US01–US14 and record pass or fail with screenshots
