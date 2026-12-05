<p align="center">
  <img src="public/readme-demo.gif" alt="Animated preview of Avijit Roy’s macOS-inspired developer portfolio" width="100%" />
</p>

<h1 align="center">Avijit Roy · Frontend Developer</h1>

<p align="center">
  An interactive portfolio presented as a desktop-inspired web experience.
</p>

<p align="center">
  <a href="https://avijit-macos-portfolio.vercel.app/"><strong>Explore the live portfolio ↗</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/developeravijit">GitHub</a>
  &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/avijit-roy-22a21a164">LinkedIn</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-7-7866E6?style=flat-square&logo=vite&logoColor=white" alt="Vite 7" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-0EA5E9?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
  <img src="https://img.shields.io/badge/JavaScript-ES_Modules-F0DB4F?style=flat-square&logo=javascript&logoColor=222" alt="JavaScript ES modules" />
</p>

---

## ✨ The experience

This portfolio takes the familiar feel of a computer desktop and turns it into a way to explore a developer’s work. Open the app-style windows to browse projects, skills, articles, photos, a résumé, and contact links.

| 🗂️ Explore work                                                        | 💻 See skills                                                                        | 🖼️ Browse more                                                        |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------- |
| Open the project Finder to see selected web projects and design links. | Visit the terminal-inspired skills window and learn about the tools behind the site. | Open the gallery, articles, résumé, or contact windows from the dock. |

## 🧩 Projects featured

- **Indiglam** — a jewellery storefront concept with a polished product-focused design. [Visit site](https://indiglam.vercel.app/)
- **Portfolio** — a personal portfolio website. [Visit site](https://avijitroy.vercel.app/)
- **FitIn** — a fitness-themed website. [Visit site](https://fitin-fitness.vercel.app/)
- **NFTX** — an NFT marketplace concept with a dark visual style. [Visit site](https://nftx-art.vercel.app/)

Design files are linked from the project entries inside the portfolio.

## 🛠️ Skills and tools in this project

| Skill                             | Where it appears                                                           |
| --------------------------------- | -------------------------------------------------------------------------- |
| React and JavaScript              | Building the interactive site from reusable UI components                  |
| UI development                    | Translating a desktop-inspired visual design into a working web experience |
| State management with Zustand     | Tracking open windows and their order on the desktop                       |
| Animation with GSAP               | Adding motion and drag interactions to the interface                       |
| Styling with Tailwind CSS and CSS | Creating the page layout, app windows, and visual details                  |
| Frontend tooling                  | Running the development server and creating production builds with Vite    |
| Quality checks                    | Checking source code with ESLint                                           |
| Design collaboration              | Keeping Figma design links with the featured projects                      |

**Other libraries:** Lucide React for icons, React PDF for résumé viewing, and React Tooltip for tooltips.

## 🚀 Run the project locally

Want to try it on your computer? Install [Node.js](https://nodejs.org/) first, then run:

```bash
git clone https://github.com/developeravijit/macos-portfolio.git
cd macos-portfolio
npm install
npm run dev
```

Open the local address shown in the terminal (usually `http://localhost:5173`).

### Handy commands

| Command           | Purpose                                                           |
| ----------------- | ----------------------------------------------------------------- |
| `npm run dev`     | Start the local development server                                |
| `npm run build`   | Create the production-ready site in `dist/`                       |
| `npm run preview` | Preview the production build on your computer                     |
| `npm run lint`    | Run the ESLint code checks                                        |
| `npm run deploy`  | Publish the `dist/` folder using the included GitHub Pages script |

## 🗺️ Where things live

```text
src/
├── components/   # Desktop shell, menu bar, dock, and shared interface pieces
├── windows/      # Portfolio apps such as Finder, Gallery, Resume, and Contact
├── constants/    # Portfolio content and app configuration
├── store/        # Shared window state (Zustand)
└── hoc/          # Reusable window behavior
public/
├── images/       # Photos, project art, and interface images
├── icons/        # SVG icons
├── videos/       # Background videos
└── files/        # Résumé PDFs
docs/
└── readme-demo.gif # Animated preview shown at the top of this README
```

## 🌐 Deployment

The project includes Vercel and GitHub Pages configuration. Vite uses the root path on Vercel and the `/macos-portfolio/` base path for GitHub Pages. The `npm run deploy` command publishes the built `dist/` folder to GitHub Pages.

## 👋 About Avijit

Avijit Roy is a web developer interested in building polished, interactive web experiences. Visit the [portfolio](https://avijit-macos-portfolio.vercel.app/) to explore the work, then connect on [GitHub](https://github.com/developeravijit) or [LinkedIn](https://www.linkedin.com/in/avijit-roy-22a21a164).

<p align="center"><sub>Designed as a desktop. Built for the web.</sub></p>
