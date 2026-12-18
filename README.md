# Dhia Eddine Saied - Developer & Designer Portfolio

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-r125-000000?logo=threedotjs&logoColor=white)

A single-page portfolio that brings full-stack development and UI/UX design together around an interactive 3D workspace.

## Table of Contents

- [Overview](#overview)
- [Project Objectives](#project-objectives)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [UI/UX Design](#uiux-design)
- [Project Architecture](#project-architecture)
- [Installation](#installation)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [Screenshots & Preview](#screenshots--preview)
- [Video Presentation](#video-presentation)
- [Performance & Optimization](#performance--optimization)
- [Responsive Design](#responsive-design)
- [Security](#security)
- [Future Improvements](#future-improvements)
- [Author](#author)
- [License](#license)

## Overview

This repository contains the personal portfolio of Dhia Eddine Saied, a Full Stack Developer and UI/UX Designer based in Nabeul, Tunisia. It introduces a professional profile, skills, and services, and presents the work in two independent tracks:

| Track | Content |
|-------|---------|
| Full Stack Development | 97 projects covering web, mobile, 3D, desktop, and IoT |
| UI/UX Design | 33 case studies covering product interfaces, dashboards, landing pages, and design systems |

The site is written in plain HTML, CSS, and JavaScript, with no framework, package manager, or build step.

## Project Objectives

- Present development and product design as two complementary crafts in one place.
- Help visitors find relevant work quickly through search and filters.
- Document each project with visuals, a description, key features, and its technology stack.
- Make it easy for recruiters and clients to open the resume and get in touch.
- Offer a distinctive visual experience that remains accessible and usable on any device.

## Features

| Area | Description |
|------|-------------|
| Preloader | Progress based on real milestones (page, fonts, 3D scene, full load), limited to about seven seconds if a resource is slow. |
| 3D hero | Isometric developer workspace built with Three.js. Objects such as the monitor, bookshelf, and phone show tooltips and link to sections of the page. |
| About | Profile summary, areas of focus, location, availability, and spoken languages. |
| Skills | 57 technologies and tools in 9 categories, with tabs that highlight one category at a time. |
| Development projects | Live search, platform filters, technology filters, and a "Show more projects" button that reveals results in batches. |
| Design projects | Bento-style gallery with its own search and filters by type of work. |
| Project details | Modal window with an image and video gallery, thumbnails, features, technologies, and links to GitHub, LinkedIn, or other project resources where available. |
| Gallery navigation | Previous and next buttons, arrow keys, and swipe gestures on touch devices. |
| Colour chart | Interactive fan of palette colours for design projects, with one-click copying of HEX codes. |
| Shareable projects | Each project has its own address in the form `#project=<id>`. |
| Services | Web development, mobile development, UI/UX design, CMS and e-commerce, and IT maintenance. |
| Contact | Contact form with validation and status messages, alongside direct contact details and social links. |
| Resume | One-click access to the English resume in PDF format. |
| Navigation aids | Scroll progress bar, active section highlighting, mobile menu, skip link, and back-to-top button. |

## Technologies Used

| Technology | Purpose |
|------------|---------|
| HTML5 | Semantic structure, native `<dialog>` modal, and inline SVG icon sprite |
| CSS3 | Custom properties, Grid and Flexbox layouts, animations, and media queries |
| JavaScript (ES6+) | Project data, rendering, search, filters, gallery, and form handling |
| Three.js r125 | WebGL rendering of the 3D hero scene |
| OrbitControls | Camera rotation in the 3D scene on devices with a mouse or trackpad |
| Web3Forms | Delivery of contact form messages |
| Google Fonts | Space Grotesk, Inter, and JetBrains Mono |

Three.js, OrbitControls, and the fonts are loaded from public CDNs.

## UI/UX Design

- **Visual identity:** a dark interface with blue and cyan gradients and amber and green accents.
- **Typography:** Space Grotesk for headings, Inter for body text, and JetBrains Mono for technical labels.
- **Design tokens:** colours, radii, shadows, and easing curves are defined as CSS custom properties.
- **Layout:** card grids for development projects and a bento grid for design case studies.
- **Micro-interactions:** scroll reveals, animated counters, cursor-following highlights, and muted video previews on hover.
- **Accessibility:** skip link, visible focus styles, labelled controls, live regions, keyboard navigation, and focus returned to its origin when a project closes.
- **Reduced motion:** animations are shortened or disabled when `prefers-reduced-motion` is enabled.
- **Honest visuals:** illustrative covers used for projects without published screenshots are identified as concept covers in the project details.

## Project Architecture

The portfolio is a static, client-side application. All markup, styles, scripts, and project data live in `index.html`, while media files are stored in `assets/`.

```mermaid
flowchart LR
    Data["Project data<br/>PROJECTS, DEV_MEDIA, SKILL_GROUPS"] --> UI["Rendering, search and filters"]
    Media["assets/<br/>images, logos, videos"] --> UI
    UI --> Modal["Project details"]
    Scene["Three.js hero scene"] --> Page["index.html"]
    UI --> Page
    Page --> Form["Contact form"]
    Form --> API["Web3Forms API"]
```

| Part of `index.html` | Responsibility |
|----------------------|----------------|
| Inline styles | Design tokens, components, animations, and responsive rules |
| Preloader script | Tracks loading milestones and reveals the page |
| Data script | Declares skills, filters, projects, and media |
| 3D scene script | Builds and animates the workspace and its interactive objects |
| Interface script | Handles navigation, rendering, filters, the project modal, and the contact form |

If Three.js or WebGL is unavailable, the hero falls back to a gradient background and the rest of the site remains usable.

## Installation

**Requirements**

- A modern browser with JavaScript enabled; WebGL is recommended for the 3D scene
- Git, to clone the repository
- Any static file server; the example below uses Python 3

```bash
git clone https://github.com/dhiasaied/Portfilio-Dhia.git
cd Portfilio-Dhia
```

There are no dependencies to install and nothing to build.

## Getting Started

Start a local server from the project folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

An internet connection is required for the 3D scene, web fonts, profile picture, and contact form.

## Project Structure

```text
Portfilio-Dhia/
├── index.html                  # Markup, styles, scripts, and project data
├── README.md
├── assets/
│   ├── linkedin/               # UI/UX case study visuals
│   ├── logos/                  # Technology logos
│   └── projects/               # Development project screenshots
│       ├── concepts/           # Illustrative covers
│       ├── previews/           # Preview covers for selected projects
│       ├── thumbs/             # Card and gallery thumbnails
│       ├── videos/             # Project walkthroughs (MP4)
│       └── README.txt          # Notes on importing screenshots
└── Download/
    └── CV_Dhia_Eddine_Saied_EN.pdf
```

## Configuration

No environment variables are required. All settings are edited directly in `index.html`:

| Setting | Location |
|---------|----------|
| Projects and case studies | `PROJECTS` array |
| Screenshots and LinkedIn posts of development projects | `DEV_MEDIA` object |
| Illustrative covers | `CONCEPT_COVERS` array |
| Skills and logos | `SKILL_GROUPS` array |
| Development filters | `DEV_CATS` and `DEV_TECH` arrays |
| Design filters | `UX_TYPES` array and `UX_TYPE_OF` object |
| Design colour charts | `UX_PALETTE` object |
| Colours, fonts, and spacing | CSS custom properties in `:root` |
| Contact form | `access_key` field in the form with the ID `contact-form` |
| Resume | PDF file in `Download/` and its link in the navigation bar |

**Adding screenshots to a development project**

1. Save the images as `assets/projects/<id>-1.jpg`, `<id>-2.jpg`, and so on.
2. Save matching thumbnails under the same names in `assets/projects/thumbs/`.
3. Declare the number of images in `DEV_MEDIA`:

```js
myproject: { source: 'upload', images: 3 },
```

If you reuse this project, replace the Web3Forms access key with your own so that messages reach your inbox.

## Screenshots & Preview

The images below are a selection of the work presented in the portfolio.

**Development projects**

| ROLEX | EXIST |
|:---:|:---:|
| ![ROLEX project](assets/projects/rolex-1.jpg) | ![EXIST project](assets/projects/exist-1.jpg) |
| **Sofrania** | **Carthago** |
| ![Sofrania project](assets/projects/sofrania-1.jpg) | ![Carthago project](assets/projects/carthago-1.jpg) |

**UI/UX case studies**

| Wayline OS | Pulsegrid |
|:---:|:---:|
| ![Wayline OS case study](assets/linkedin/wayline-1.jpg) | ![Pulsegrid case study](assets/linkedin/pulsegrid-1.jpg) |

The repository does not yet include a screenshot of the portfolio interface itself. To preview it, follow the steps in [Getting Started](#getting-started).

## Video Presentation

A video presentation of the portfolio itself is not yet available.

The site does include video walkthroughs for 17 development projects, stored in [`assets/projects/videos/`](assets/projects/videos/). They play inside the project details window, with a muted preview on hover for devices with a mouse or trackpad.

## Performance & Optimization

- Project card images and gallery thumbnails use native lazy loading and asynchronous decoding.
- Development project cards use dedicated thumbnails instead of full-size screenshots where available.
- Development projects are displayed in batches of 12.
- Videos are requested only when a visitor hovers over a card or opens a project.
- The 3D scene stops rendering when it is off-screen or the browser tab is hidden.
- The rendering pixel ratio is capped, with a lower limit on small screens.
- Scroll reveals and counters rely on `IntersectionObserver`, and search input is debounced.
- Adjacent gallery images are preloaded for smoother navigation.

## Responsive Design

The layout adapts from large desktop screens to small phones. The main breakpoints are:

| Breakpoint | Main adaptation |
|------------|-----------------|
| `1100px` | The navigation links collapse into a mobile menu |
| `1000px` | Project, skill, and service grids move to fewer columns |
| `900px` | The hero, About, and Contact sections adopt a compact layout |
| `760px` | The track cards stack and the project window adapts to small screens |
| `640px` | Project, design, and service grids become a single column |
| `600px` and `520px` | Spacing, forms, and buttons are refined for phones |

The 3D camera is reframed for each screen format. On touch devices, orbit controls are disabled so that page scrolling remains natural.

## Security

- Project text is HTML-escaped before it is inserted into the page.
- Links that open in a new tab use `rel="noopener"`.
- The contact form combines client-side validation with a hidden honeypot field to reduce spam.
- Messages are sent over HTTPS to Web3Forms; the site has no server or database of its own.
- The embedded preview component restricts external pages with the iframe `sandbox` attribute.

The Web3Forms access key is visible in the page source because the form is submitted directly from the browser. It should be treated as a public identifier, not as a secret.

## Future Improvements

The following ideas are possible next steps and are not yet implemented:

- Move project data, styles, and scripts into separate files to simplify maintenance.
- Convert images to modern formats such as WebP or AVIF.
- Add a French version of the site.
- Add a Content Security Policy and integrity checks for third-party scripts.
- Replace the remaining concept covers with real project screenshots.
- Add a screenshot and a short video presentation of the portfolio.

## Author

Dhia Eddine Saied - Full Stack Developer and UI/UX Designer

<<<<<<< HEAD
- GitHub: [@dhiasaied](https://github.com/dhiasaied)
- LinkedIn: [saied-dhia](https://www.linkedin.com/in/saied-dhia/)
- TikTok: [@devdhia](https://www.tiktok.com/@devdhia)
=======
* GitHub: @dhiasaied
* LinkedIn: saied-dhia
* TikTok: @devdhia
>>>>>>> 0741c3d (Premier commit)

## License

© Dhia Eddine Saied — All Rights Reserved.
