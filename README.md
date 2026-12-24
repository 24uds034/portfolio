# Sasikumar — Personal Portfolio

A modern, responsive personal portfolio website built with **HTML5**, **CSS3**, and **Vanilla JavaScript**. It is completely static and ready for deployment on **GitHub Pages**.

## Project Structure

```text
portfolio/
├── index.html
├── style.css
├── script.js
├── assets/
│   ├── images/
│   │   └── (place profile.jpg here if you want a photo)
│   └── resume/
│       └── (place resume.pdf here)
└── README.md
```

## Features

- Dark and light theme toggle (saved in `localStorage`)
- Responsive layout for desktop, tablet, and mobile
- Sticky navigation bar with active link highlighting on scroll
- Animated mobile navigation menu
- Smooth scrolling and scroll reveal animations (with `prefers-reduced-motion` support)
- Subtle animated ambient background grid and gradient orbs
- Accessible semantic HTML, keyboard navigation, and Open Graph metadata
- Inline SVG icons (zero broken icon CDN dependencies)
- Balanced skills cards (no percentage ratings)
- Vertical education timeline
- Internship and academic project showcase cards
- Contact section with email link, copy-to-clipboard button, LinkedIn link, and validated contact form
- Footer with social links and back-to-top button (plus floating back-to-top button on scroll)

## Run Locally

Open `index.html` directly in any modern browser. No build tools, Node.js, or package installations are required. Google Fonts load from a CDN with clean system font fallbacks if offline.

## Customize With Your Files

1. **Profile Image (Optional)**
   - Place your portrait photo at `assets/images/profile.jpg`.
   - In `index.html`, find the comment `PROFILE IMAGE SLOT` inside `.hero-art` and replace `.code-window` with:
     ```html
     <img class="profile-photo" src="assets/images/profile.jpg" alt="Portrait of Sasikumar">
     ```
2. **Resume PDF**
   - Place your resume PDF at `assets/resume/resume.pdf`.
   - In `index.html`, find the comment `RESUME DOWNLOAD PLACEHOLDER` and replace the `#resume-btn` `<button>` with:
     ```html
     <a class="button button-ghost" href="assets/resume/resume.pdf" download="Sasikumar_Resume.pdf">
       Download Resume
     </a>
     ```
3. **GitHub Profile & Project Repository Links**
   - In `index.html`, replace the placeholder `<button>` elements (`data-placeholder="repo"` and `data-placeholder="github"`) with real `<a>` links once your repository and profile URLs are ready.

## Contact Form Note

This is a static frontend site, so the contact form **does not send or store messages** on its own. It validates Name, Email, and Message in the browser. To receive real submissions, connect it to a backend or form service such as Formspree or Web3Forms.

## Deploy on GitHub Pages

1. Create a new public repository on GitHub:
   - For a user site: name it `YOUR-USERNAME.github.io`
   - For a project site: use any name, e.g., `portfolio`
2. Upload all project files (`index.html`, `style.css`, `script.js`, `README.md`, and `assets/`) to the root of the repository. Using Git:
   ```bash
   git init
   git add index.html style.css script.js README.md assets
   git commit -m "Initial portfolio website"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   git push -u origin main
   ```
3. Go to your repository on GitHub → **Settings** → **Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then click **Save**.
6. Wait 1–2 minutes for GitHub Pages to build and publish your site.

### Published URL Format

- User site: `https://YOUR-USERNAME.github.io/`
- Project site: `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`

All asset paths in this project are relative (`style.css`, `script.js`, `assets/...`), so both URL formats work out of the box.
