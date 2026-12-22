# Ritik Panchal — Developer Portfolio

My personal portfolio website: a single-page React app that showcases my skills, work experience, projects and education, with a working contact form.

**Live site:** [ritikpcl-portfolio.netlify.app](https://ritikpcl-portfolio.netlify.app)

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Material UI](https://img.shields.io/badge/MUI-5-007FFF?logo=mui&logoColor=white)
![styled-components](https://img.shields.io/badge/styled--components-5-DB7093?logo=styledcomponents&logoColor=white)
![EmailJS](https://img.shields.io/badge/EmailJS-contact%20form-FF6C37)

## Features

- **Hero section** with an animated background, typewriter effect cycling through my roles, and a "Check Resume" button
- **Skills** grouped into Backend, Frontend, Languages, Core Subjects and Tools, each with logos
- **Experience timeline** (MUI Lab `Timeline`) with role, dates, description and tech used for each position
- **Projects** shown as cards; clicking one opens a details modal with tags, team members and links to the code and live app
- **Education timeline** with institutions, dates and grades
- **Contact form** that sends messages straight to my inbox via EmailJS, with a success snackbar
- **Responsive navbar** with smooth in-page navigation and a mobile menu
- **Data-driven content** — all text lives in `src/data/constants.js`, so updating the site means editing one file
- Themed with styled-components `ThemeProvider` (dark theme by default; light theme defined)

## Tech stack

| Area | Technology |
| --- | --- |
| UI library | React ^18.0.0 (Create React App, react-scripts 5.0.1) |
| Styling | styled-components ^5.3.5, Emotion ^11.11 |
| Components | Material UI ^5.13.1, MUI Lab (Timeline), MUI Icons |
| Animation | typewriter-effect ^2.19.0 |
| Icons | react-icons ^4.3.1 |
| Contact form | @emailjs/browser ^3.11.0 |
| Routing | react-router-dom ^6.3.0 (plus CSS smooth scrolling for in-page links) |
| Deployment | Vercel; `gh-pages` script also available |

## Project structure

```
ritik-portfolio/
├── public/              # index.html, manifest, profile photo
└── src/
    ├── App.js           # Page layout and project-modal state
    ├── components/      # Navbar, HeroSection, Skills, Experience, Projects,
    │                    # ProjectDetails, Education, Contact, Footer, Cards, ...
    ├── data/
    │   └── constants.js # Bio, skills, experience, education and projects
    ├── images/          # Hero image
    ├── themes/ utils/   # Dark and light theme definitions
    └── index.js
```

## Getting started

### Prerequisites

- Node.js (LTS recommended) and npm

### Installation

```bash
git clone https://github.com/Ritikpcl/ritik-portfolio.git
cd ritik-portfolio
npm install
```

### Scripts

| Command | What it does |
| --- | --- |
| `npm start` | Runs the dev server at http://localhost:3000 |
| `npm run build` | Creates a production build in `build/` |
| `npm test` | Runs the test runner |
| `npm run deploy` | Builds and publishes `build/` to GitHub Pages (`gh-pages`) |

### Customising

- Edit `src/data/constants.js` to change the bio, resume link, skills, experience, education and projects.
- The contact form uses EmailJS; to use your own account, replace the service ID, template ID and public key in `src/components/Contact/index.js`.

## Author

**Ritik Panchal** — Software Engineer, B.Tech Software Engineering, Delhi Technological University (2024)

[GitHub](https://github.com/Ritikpcl) · [LinkedIn](https://www.linkedin.com/in/ritik-panchal-9444b0240/)
