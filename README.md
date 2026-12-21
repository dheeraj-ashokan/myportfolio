Dheeraj Ashokan | Portfolio

Personal portfolio of Dheeraj Ashokan, a web developer and designer based in Dubai, UAE. It showcases custom PHP, JavaScript and WordPress websites and web apps.

Live site: https://dheeraj-ashokan.github.io/myportfolio/

Features
Full-width hero banner with a black and peacock-blue theme
Services, about and FAQ sections
Project grid with filters (All, WordPress, PHP sites, Web apps)
A separate page for each of the 14 projects, with screenshot, type and technologies
Responsive layout for phones, tablets and desktops
Contact section and footer with email, phone, resume download and profile links
No build step, no frameworks: plain HTML, CSS and a little JavaScript
Project structure
myportfolio/
├── index.html            Home page
├── portfolio.css         Styles shared by every page
├── DHEERAJ-CV.pdf        Resume (linked from the site)
├── projects/             One HTML page per project
│   ├── nidm.html
│   ├── halsa-fitness.html
│   └── ...
└── images/
    └── projects/         Project screenshots (-sm = card thumbnail)
Run locally

No installation needed. Open index.html in a browser.

To serve it from a local web server instead:

bash
python3 -m http.server 8000

Then visit http://localhost:8000.

Deploy on GitHub Pages
Push these files to the root of your repository.
Go to Settings → Pages.
Under Build and deployment, choose Deploy from a branch, pick your main branch and the / (root) folder, then save.
After a minute or two the site is live at https://<username>.github.io/<repository>/.
Editing the content
Text and sections: edit index.html.
Colors: change the variables at the top of portfolio.css (--acc is the main peacock blue, --at is the lighter text accent).
Add a project:
Copy any file in projects/, rename it and edit the title, description and technologies.
Add two images to images/projects/: your-project.jpg (about 1000 × 625) and your-project-sm.jpg (about 640 × 400).
Copy an existing project card in the project grid in index.html and point its links and image to the new files.
Resume: replace DHEERAJ-CV.pdf, keeping the same file name.
Built with
HTML5
CSS3 (custom properties, grid, flexbox)
Vanilla JavaScript
Google Fonts: Bricolage Grotesque and IBM Plex Mono
Contact
Email: dheerajea@gmail.com
Location: Dubai, United Arab Emirates
License

© 2026 Dheeraj Ashokan. All rights reserved. The project screenshots belong to their respective clients and brands.
