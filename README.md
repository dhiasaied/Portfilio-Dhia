# Dhia Eddine Saied - Developer Portfolio

## Overview

This repository contains the personal portfolio of Dhia Eddine Saied, Full Stack Developer and UI/UX Designer from Nabeul, Tunisia. The site presents a profile, a skills overview, a searchable catalogue of development projects and UI/UX design case studies, the services offered, and a contact form. It is a single, self-contained `index.html` file built with HTML, CSS, vanilla JavaScript, and Three.js, accompanied by project screenshots, technology logos, and a downloadable resume.

## Project Objectives

- Present two complementary crafts, full-stack development and product design, in one place.
- Let visitors explore dozens of projects quickly through search and filters.
- Showcase each project with screenshots, a description, features, and its technology stack.
- Make it easy for recruiters and clients to download the resume and get in touch.

## Features

| Section | Description |
|---------|-------------|
| Preloader | Loading screen with a progress indicator. |
| Hero | Name, title, and an interactive Three.js 3D scene with orbit controls and contextual tooltips. |
| About | Profile highlights: full-stack delivery, product design, and inclusive design. |
| Skills | Tabbed skill categories (frontend, backend, and more) and a technology toolkit. |
| Development projects | Catalogue of public repositories with live search, category filters (web, mobile, desktop, 3D), technology filters, and a "show more" control. |
| Design projects | UI/UX case studies with their own search and filters. |
| Project modal | Image gallery with thumbnails, previous and next navigation, features, technology stack, links, and an optional on-demand live preview in an iframe. |
| Services | Web development, mobile development, UI/UX design, CMS and e-commerce, and IT maintenance. |
| Contact | Contact form sent through the Web3Forms service, with validation, status messages, and a honeypot field against spam. |
| Resume | One-click access to the English resume (PDF). |
| Navigation helpers | Scroll progress bar, mobile menu, and back-to-top button. |

## Technologies Used

| Technology | Usage |
|------------|-------|
| HTML5 | Page structure and inline SVG icon sprite |
| CSS3 | Custom design system, animations, and media queries (inline) |
| JavaScript (ES6+) | Project data, rendering, filters, modal, and form logic (inline) |
| Three.js r125 | 3D hero scene rendered with WebGL |
| OrbitControls | Camera interaction in the 3D scene |
| Web3Forms | Contact form delivery |
| Google Fonts | Inter, JetBrains Mono, and Space Grotesk |

## UI/UX Design

- A dark, technical aesthetic with cyan accents and three complementary typefaces (Space Grotesk for display, Inter for text, JetBrains Mono for labels).
- Bento-style project grids that balance density and readability.
- Accessible markup with ARIA roles, labels, and live regions for dynamic content such as filter results and form status.
- Motion that respects the `prefers-reduced-motion` user preference.

## Project Architecture

The portfolio is a single-page, static website. All styles, scripts, and project data live inside `index.html`; media files are stored in `assets/`:

```
index.html        ->  markup, styles, scripts, and the PROJECTS data array
assets/projects/  ->  screenshots of development projects
assets/linkedin/  ->  images of design case studies
assets/logos/     ->  technology logos
Download/         ->  resume in PDF format
```

The 3D scene fails gracefully when WebGL is not available.

## Installation

```bash
git clone https://github.com/dhiasaied/Portfilio-Dhia.git
cd Portfilio-Dhia
```

No dependencies need to be installed.

## Getting Started

Serve the folder with any static server so that all assets load correctly:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project Structure

```
Portfilio-Dhia/
├── index.html
├── assets/
│   ├── projects/
│   ├── linkedin/
│   └── logos/
└── Download/
    └── CV_Dhia_Eddine_Saied_EN.pdf
```

## Configuration

- **Projects**: edit the `PROJECTS` array in `index.html` to add or update a project (title, repository, categories, technologies, description, and images).
- **Contact form**: the form posts to Web3Forms; replace the access key in `index.html` with your own to receive messages.
- **Resume**: replace the PDF in `Download/` and keep the link in `index.html` in sync.

## Screenshots & Preview

The `assets/projects/` and `assets/linkedin/` folders contain the screenshots displayed for each project inside the portfolio. No screenshot of the portfolio itself is currently included; run it locally as described in [Getting Started](#getting-started) to preview it.

## Video Presentation

No video presentation is currently available for this project.

## Performance & Optimization

- A single HTML document with inline CSS and JavaScript, which avoids extra requests for code.
- Lazy-loaded images and live previews loaded only on demand.
- A preloader that hides the initial rendering of the 3D scene.
- `IntersectionObserver`-based reveal animations.

## Responsive Design

The stylesheet defines breakpoints at `1100px`, `1000px`, `900px`, `640px`, `600px`, and `520px`, with a collapsible mobile menu, so the layout adapts from large desktops to small phones.

## Security

- External links open with `rel="noopener"`.
- The contact form uses client-side validation, a honeypot field against bots, and a third-party delivery service instead of exposing an email server.
- Live project previews are loaded in an iframe only after an explicit user action.

## Future Improvements

- Move project data to a separate JSON file to simplify maintenance.
- Add a French version of the site.
- Optimize and convert screenshots to modern formats such as WebP or AVIF.
- Add a screenshot and a short video presentation of the portfolio to this repository.

## Author

**Dhia Eddine Saied** - Full Stack Developer and UI/UX Designer

- GitHub: [@dhiasaied](https://github.com/dhiasaied)
- LinkedIn: [saied-dhia](https://www.linkedin.com/in/saied-dhia/)

## License

No license file is currently included in this repository. All rights are reserved by the author unless a license is added.
