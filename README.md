# Accente Group — Company Website

🔗 **Live Site:** https://shyamrpatel29.github.io/accente-group-website/

A multi-page responsive website built for **Accente Group, Inc.**, a hotel management and real estate development company based in the Upstate South Carolina region. This site was designed and hand-coded from scratch using **HTML, CSS, and JavaScript** — no frameworks, no templates, no AI-assisted code generation.

## About the Project

Accente Group needed a web presence to showcase their hotel portfolio, development projects, and services. I built this site to solve a real business need: giving the company a professional online hub that connects visitors to property details, booking links, and team contact information.

The site is intentionally lightweight and dependency-free. It loads fast, works on mobile, and is easy for non-technical team members to understand and update.

## Pages

| Page | Description |
|------|-------------|
| `index.html` | Homepage with hero section, property grid, project cards, services overview, and brand pyramid |
| `properties.html` | Detailed listings for 9 hotel properties with addresses, descriptions, and booking links |
| `projects.html` | Current and completed development projects (Clemson Towncenter, Home2 Suites) |
| `services.html` | Operations management and project development service descriptions |
| `about.html` | Company mission, principles, and vision |
| `contact.html` | Leadership team directory with email links |

## Tech Stack

- **HTML5** — semantic markup, responsive meta viewport
- **CSS3** — flexbox layouts, hover transitions, media queries for mobile
- **JavaScript** — mobile nav toggle, dynamic copyright year
- **Google Fonts** — Poppins typeface
- **Google Material Icons** — mobile menu icons

## How to Run

No build tools, no dependencies, no install steps. Just open the site in a browser:

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/accente-group-website.git
   cd accente-group-website
   ```

2. Open `index.html` in your browser:
   ```bash
   # macOS
   open index.html

   # Windows
   start index.html

   # Linux
   xdg-open index.html
   ```

   Or simply double-click `index.html` in your file explorer.

> **Note:** The `Images/` folder containing property photos and branding assets is not included in this repository to keep file sizes manageable. The site structure and all code are fully intact — add your own images to the `Images/` directory to see the full site in action.

## Repository Structure

```
accente-group-website/
├── index.html          # Homepage
├── properties.html     # Hotel property listings
├── projects.html       # Development projects
├── services.html       # Service offerings
├── about.html          # Mission, principles, vision
├── contact.html        # Team contacts
├── style.css           # All styles (single stylesheet)
├── Images/             # Property photos & branding (not tracked)
└── README.md
```

## Key Features

- **Fully responsive** — mobile hamburger menu with slide-in navigation
- **Property grid** — image cards with hover overlays linking to detail sections
- **Anchor navigation** — homepage cards deep-link to specific property/project sections
- **External integrations** — direct booking links (Hilton, Marriott, IHG, Choice, Wyndham), Google Maps links, and click-to-call phone numbers
- **Dynamic footer** — copyright year auto-updates via JavaScript
