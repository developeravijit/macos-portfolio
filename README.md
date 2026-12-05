Avijit Roy — macOS-Inspired Developer Portfolio
<p align="center">
  <img src="docs/readme-hero.svg" alt="A macOS-inspired portfolio desktop showing projects, skills, and contact apps" width="100%" />
</p><p align="center">
  <a href="https://avijitroy.vercel.app/">View the live portfolio</a> ·
  <a href="https://github.com/developeravijit">GitHub</a> ·
  <a href="https://www.linkedin.com/in/avijit-roy-22a21a164">LinkedIn</a>
</p>About this project
This is a personal portfolio presented as a small desktop environment inspired by macOS. Visitors can open familiar-looking windows to explore projects, read articles, browse a photo gallery, view a résumé, and get in touch.

The project demonstrates how a frontend can do more than display static sections: it brings together an interactive interface, reusable React components, shared window state, animation, and responsive styling in one experience.
What visitors can explore
- Project Finder — browse featured work, including jewellery, fitness, personal portfolio, and NFT-themed website concepts.
- Skills terminal — explore the developer skills section through a terminal-inspired window.
- Articles and gallery — open a Safari-style article view and a photo gallery.
- Résumé and contact — view the résumé panel and find contact/social links.
- Desktop interactions — use the dock and menu bar to open apps and move between windows.
- Visual design — experience a custom desktop background, icons, loading screen, and macOS-inspired controls.
Skills shown in the project
Area	Examples in this project
Frontend development	Building an interactive single-page app with React and JavaScript/JSX
UI implementation	Turning a desktop-inspired design into reusable components and app windows
State management	Keeping window visibility, focus/order, and navigation state organized with Zustand
Animation and interaction	Adding motion and drag behavior with GSAP and GSAP Draggable
Styling	Creating layouts and visual treatments with Tailwind CSS and CSS
Asset integration	Using custom images, icons, illustrations, and video backgrounds
Project tooling	Configuring Vite, ESLint, and deployment scripts


Tools and technologies
Tool	How it is used here
React 19	Builds the interface from reusable components
JavaScript (ES modules)	Application logic and configuration
Vite	Local development server and production build
Tailwind CSS 4	Utility-based styling, integrated through the Vite plugin
GSAP + Draggable	Interface animations and draggable window behavior
Zustand	Shared state for the desktop windows
Lucide React	Icon components
React PDF	PDF viewing support for the résumé window
React Tooltip	Tooltip interactions
ESLint	Code quality checks
Git and GitHub	Source control and project hosting workflow
Figma	Design files are linked from the project entries in the portfolio


Run it on your computer
You will need Node.js and npm installed.
git clone https://github.com/developeravijit/macos-portfolio.git
cd macos-portfolio
npm install
npm run dev
Open the local address printed by Vite in your browser (usually http://localhost:5173).
Useful commands
Command	What it does
npm run dev	Starts the local development server
npm run build	Creates the production build in dist/
npm run preview	Serves the production build locally for review
npm run lint	Checks the project with ESLint
npm run deploy	Publishes the dist/ folder with the configured gh-pages script


Project layout
src/
├── components/   # Desktop shell, menu bar, dock, background, and welcome screen
├── windows/      # Finder, gallery, résumé, contact, terminal, and other app windows
├── constants/    # Portfolio content and desktop/window configuration
├── store/        # Shared Zustand state
└── hoc/          # Reusable window wrapper behavior
public/
├── images/       # Portfolio images and interface assets
├── icons/        # SVG icons
├── videos/       # Background videos
└── files/        # Résumé PDFs
docs/             # README banner artwork
Deployment
The Vite configuration includes a base path for GitHub Pages and uses / when the VERCEL environment variable is set. The repository also includes a gh-pages deployment command. Choose the deployment target, configure its build settings, and publish the generated dist/ output.
About the developer
Avijit Roy is a web developer interested in building polished, interactive web experiences. Explore the portfolio for project details, design links, résumé, and ways to connect.
- Portfolio: avijitroy.vercel.app
- GitHub: @developeravijit
- LinkedIn: Avijit Roy
<p align="center">Built with React, curiosity, and a macOS-inspired desktop.</p>