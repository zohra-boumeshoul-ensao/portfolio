# Zohra Boumeshoul — Portfolio (v2)

Dark, English-language React portfolio. Built with React 18 and Vite.

## Run on Windows (VS Code / PowerShell)
Open this folder (the one with package.json), then:

```powershell
npm.cmd install
npm.cmd run dev
```
Open the local URL printed in the terminal. To build and preview production:

```powershell
npm.cmd run build
npm.cmd run preview
```

## Publish on GitHub and Vercel
1. Create a new empty repository, e.g. `portfolio`, on GitHub. Do not initialize it with a README if using the commands below.
2. Review all files, especially your photo, public contact email and certificates. The certificate files in `public/certificats` are publicly accessible once deployed. Remove any certificate you don't want public, and remove its `file` entry in `src/main.js`. Do not include private project archives, API keys, datasets, node_modules or .env files.
3. In the project terminal (stop the dev server with Ctrl+C first):

```powershell
git init
git add .
git commit -m "Create personal portfolio"
git branch -M main
git remote add origin https://github.com/zohra-boumeshoul-ensao/portfolio.git
git push -u origin main
```
Change the remote URL if you choose a different repository name. If git is not installed, install Git for Windows first. If Git asks for identity, configure your name and a GitHub noreply address or your chosen commit email. Authenticate via the browser when prompted.
4. In Vercel, choose Add New / Project, import the GitHub repository, select Vite if not detected, and deploy. Build command: `npm run build`, output directory: `dist`.
5. Copy the generated public HTTPS URL to your LinkedIn Featured section or profile website field.

## Update your content
- `src/main.js`: profile, projects, skills, certificates and experience. Add `repo:'https://github.com/...'` to a project only after its real repository is published. No project repo URLs are invented.
- `src/style.css`: dark theme, responsive layout and animations.
- `public/images/portrait.webp`: portrait.
- `public/certificats/`: seven provided certificate documents. Four additional courses are listed on the public LinkedIn profile; their local documents are not available, so they link to the profile rather than a fabricated certificate URL.
- Email uses a mailto link (no backend); the copy button copies the address. No tracking or contact form service.

## Content review
The public LinkedIn profile (https://www.linkedin.com/in/zohra-boumeshoul/) lists the ORMVA/TF summer 2025 internship and club roles, Cisco courses and HP LIFE. Review these details before publishing. Project illustrations are abstract icons, not application screenshots. Project descriptions describe team deliverables where applicable, not sole authorship. No curriculum module list is displayed. No invented proficiency percentages.

## Version 3
- Removed extracurricular experience; internship is described from a data science perspective.
- Added three certificate scans (HP LIFE, Cisco Packet Tracer, Cisco Python Essentials 1).
- Agentic AI/MCP are learning goals, not completed projects. Desktop profile sidebar; mobile responsive.
- Review public certificate images and contact details before deployment.
