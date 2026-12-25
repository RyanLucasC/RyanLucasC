<!--
  Ryan Lucas Cardoso · github.com/RyanLucasC · English version
  Palette (dark): background #0d1117 · surface #161b22 · border #30363d
                  text #e6edf3 / #c9d1d9 / #8b949e · accent #ab7df8 (used sparingly)
-->

<p align="right">
<a href="README.md"><img src="assets/buttons/lang-pt.svg" height="34" alt="PT · Português"/></a>
<a href="README.en.md"><img src="assets/buttons/lang-en-active.svg" height="34" alt="EN · English (current)"/></a>
</p>

<div align="center">

<img src="assets/hero-v10.gif" width="100%" alt="Ryan Lucas Cardoso — Software Engineering, Data and Artificial Intelligence"/>

<p>
<a href="https://ryanlucascardoso.pages.dev/en/"><img src="assets/buttons/portfolio-en.svg" height="34" alt="Portfolio"/></a>
<a href="https://www.linkedin.com/in/ryanlucascardoso/"><img src="assets/buttons/linkedin.svg" height="34" alt="LinkedIn"/></a>
<a href="https://www.instagram.com/ryanlucas.dev/"><img src="assets/buttons/instagram.svg" height="34" alt="Instagram"/></a>
<a href="mailto:ryan.lucascardoso3@gmail.com"><img src="assets/buttons/email-en.svg" height="34" alt="Email: ryan.lucascardoso3@gmail.com"/></a>
<a href="https://ryanlucascardoso.pages.dev/resume-ryan-lucas-cardoso.pdf"><img src="assets/buttons/resume-en.svg" height="34" alt="Resume (PDF)"/></a>
</p>

</div>

Software Engineering student at UEM (State University of Maringá, Brazil), focused on **Data Engineering**, cloud and AI.

## Now

- **RR Transportes e Terraplanagem** · I work in operations and built the fleet management ERP the company runs today
- **Main - Soluções em Software** · internship in Sales and as a Project Assistant
- **Cloud Native Maringá (CNCF)** · co-organizer of the local community, bringing cloud events to UEM starting in 2027
- **AWS Certified Cloud Practitioner** · preparing

## Projects

**Logistics ERP** · in production at RR Transportes e Terraplanagem
<br/>The trucking company tracked trips, costs and freight in spreadsheets, paper and WhatsApp. I built and put into production the system that replaced all of it: the manager follows the operation on a dashboard and drivers log data from their phones, even without signal.
<br/>**Process:** I delivered one part at a time and fixed what only real use revealed. Average fuel economy came out at half because mileage covered only the outbound leg; the calculation now uses the truck's odometer. And if the app restarts while taking a photo, drivers no longer lose what they typed.
<br/>**Outcome:** closing the books dropped from 8 to 3 hours, or 62.5% less time.
<br/><sub>Python · FastAPI · SQLite · JavaScript · Tailwind CSS · tests with pytest on GitHub Actions and UI tests with Playwright · Linux with nginx</sub>

<p><a href="https://ryanlucascardoso.pages.dev/en/erp/"><img src="assets/buttons/screens-en.svg" height="34" alt="See the case study"/></a></p>

**OrqSpace** · personal project, in production
<br/>Tasks, calendar, habits and spending usually live in separate apps, and typing in every purchase gets tiring. OrqSpace brings it all into one dashboard: on Android, it reads the bank notification and logs the purchase by itself, and the assistant warns you before a bill is due.
<br/>**Process:** I started by writing down the architecture, the API and the security rules, then delivered in stages. To keep the server at zero cost, syncs go into a queue that respects the free plan limits. Offline, edits wait on the device and, if there is a conflict, the person chooses the version.
<br/>**Result:** in production in the browser, on Android and on Windows, with card purchases logged without typing.
<br/><sub>JavaScript · Cloudflare Workers · PWA · Capacitor · unit and end-to-end tests on GitHub Actions</sub>

<p><a href="https://orqspace.ryanlucas-cardoso.workers.dev"><img src="assets/buttons/orqspace-en.svg" height="34" alt="Open OrqSpace"/></a></p>

**FanSentry** · personal open source project
<br/>Dell's official program for gaming laptops, Alienware Command Center, is heavy for people who only want to follow temperature and fans. FanSentry is a lightweight Windows alternative that also switches the fan mode on the Dell G15 5515, controls the keyboard light and warns when the CPU fan does not respond.
<br/>**Process:** I started by analyzing Dell's program and setting safety rules, because a mistake in fan control can overheat the laptop. I built a simulated laptop to test failures without risk, then validated on the real device. I wrote it in Rust.
<br/>**Result:** 6 MB of memory in the background, against at least 340 MB for Dell's program on the same laptop, and 17 MB on disk, against 1.1 GB.
<br/><sub>Rust · Slint · Windows API · tests on GitHub Actions</sub>

<p><a href="https://github.com/RyanLucasC/FanSentry"><img src="assets/buttons/code-en.svg" height="34" alt="See the code"/></a></p>

**Travessia** · personal project, for my own studies
<br/>My study plans were scattered across documents, notes and chats, and one question had no quick answer: what is the next step? Travessia brings it all into one sequence, with practice exams and review questions, on desktop and on the phone, even offline.
<br/>**Process:** I started by comparing planners, roadmaps and review apps, and decided to organize everything into a clear sequence, with the next step always in sight. Changing a plan on two devices could undo what was already completed; now the newest change to each item wins. A connected AI adjusts the plans through chat, and everything it does can be undone.
<br/>**Result:** in production, with 76 practice exams, 2,605 questions and 1,675 review questions. The questions were written with AI, link to a source and go through a validator.
<br/><sub>JavaScript · PWA · Cloudflare · MCP · unit and UI tests</sub>

<p><a href="https://ryanlucascardoso.pages.dev/en/#projeto-travessia"><img src="assets/buttons/travessia-en.svg" height="34" alt="See the Travessia screens"/></a></p>

**This portfolio** · resume as code
<br/>A website, a resume and their translations are usually updated by hand, in separate places, and soon start to contradict each other. Here, the content lives in one data file per language, and both the site and the PDF come from it. Vega, an AI assistant, answers from the same resume.
<br/>**Process:** I started with the data and the rules that block publishing if something is missing in one language or looks sensitive. When Vega came in, I fixed a failed deploy and answers that came back blank; a second model now stands by as backup.
<br/>**Result:** site and PDF published together on every change, scoring 100 on Lighthouse for performance, accessibility, best practices and SEO.
<br/><sub>Astro · Tailwind CSS · Cloudflare · Workers AI</sub>

<p><a href="https://ryanlucascardoso.pages.dev/en/"><img src="assets/buttons/site-en.svg" height="34" alt="Visit the site"/></a> <a href="https://github.com/RyanLucasC/ryanlucas-portfolio"><img src="assets/buttons/code-en.svg" height="34" alt="See the code"/></a></p>

## Tech stack

<p>
<img src="assets/stack/python.svg" height="40" alt="Python"/>
<img src="assets/stack/javascript.svg" height="40" alt="JavaScript"/>
<img src="assets/stack/sql.svg" height="40" alt="SQL"/>
<img src="assets/stack/fastapi.svg" height="40" alt="FastAPI"/>
<img src="assets/stack/sqlite.svg" height="40" alt="SQLite"/>
<img src="assets/stack/html.svg" height="40" alt="HTML"/>
<img src="assets/stack/css.svg" height="40" alt="CSS"/>
<img src="assets/stack/tailwind-css.svg" height="40" alt="Tailwind CSS"/>
<img src="assets/stack/astro.svg" height="40" alt="Astro"/>
<img src="assets/stack/pwa.svg" height="40" alt="PWA"/>
<img src="assets/stack/linux.svg" height="40" alt="Linux"/>
<img src="assets/stack/nginx.svg" height="40" alt="nginx"/>
<img src="assets/stack/cloudflare.svg" height="40" alt="Cloudflare"/>
<img src="assets/stack/git.svg" height="40" alt="Git"/>
<img src="assets/stack/pytest.svg" height="40" alt="pytest"/>
<img src="assets/stack/playwright.svg" height="40" alt="Playwright"/>
<img src="assets/stack/github-actions.svg" height="40" alt="GitHub Actions"/>
</p>

**AI** · in the products and in my development tools

<p>
<img src="assets/stack/workers-ai.svg" height="40" alt="Workers AI"/>
<img src="assets/stack/llm-apis.svg" height="40" alt="LLM APIs"/>
<img src="assets/stack/claude-code.svg" height="40" alt="Claude Code"/>
<img src="assets/stack/antigravity.svg" height="40" alt="Antigravity"/>
</p>

<img src="assets/divider.svg" width="100%" alt=""/>

<div align="center">
<sub>Open to internships in data, cloud or software development &nbsp;·&nbsp; Maringá, Brazil</sub>
</div>
