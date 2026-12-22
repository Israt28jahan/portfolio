# Israt Jahan — Portfolio

My personal portfolio: who I am, the projects I have built, what I am learning, and how to reach me.
Plain HTML, Tailwind CSS and vanilla JavaScript — no build step, no framework, no `node_modules`.

**Live site:** https://israt28jahan.github.io/portfolio/

![The portfolio home page](screenshot.png)

## 🎯 The problem this solves

A CV is one page of claims that nobody can check. For a junior developer that is the worst possible
format: the work is the only thing that makes the claims believable, and a PDF cannot show the work.

This site is built around that. Every project links to its live demo *and* its source, so a claim is
one click from proof. The skills section says **solid**, **comfortable** or **learning** instead of
drawing five stars, because an honest "learning" is worth more in an interview than an inflated
"expert". There is a learning log of what confused me each week, because a portfolio shows finished
things and most of the real work is unfinished. And there is a two-minute video, because reading
about someone is not the same as hearing them talk about their own work.

The second problem it solves is a practical one: I need to be able to edit it myself. A framework
portfolio I could not change would be useless the first time an employer asked for a change.

## ✨ Features

- **Responsive single-page layout** with a sticky nav that highlights the section you are reading
- **Scroll-reveal animations** on every section, done with `IntersectionObserver` — no animation library
- **Projects** with live demo links, source links and a detail page each (stack, decisions, challenges, what is next)
- **Honest skills section** — levels described in words, not rated out of five
- **Learning log** — dated notes of what confused me and what fixed it
- **Blog** — long-form posts about things that actually happened
- **Video resume** embedded as a portrait player sized for a vertical recording
- **Downloadable resume** as a one-page PDF
- **Mobile menu**, smooth scrolling and scroll padding so anchors never land under the nav
- **Dark theme throughout**, with one accent colour used consistently

## 🧰 Built with

| Technology | Usage |
| --- | --- |
| **HTML5** | Semantic structure — one home page plus a detail page per project and per blog post |
| **Tailwind CSS** (Play CDN) | All styling, with a small custom theme (`ink`, `panel`, `mint`, `soft`) configured inline |
| **Vanilla JavaScript (ES6)** | Mobile menu, scroll-spy nav, reveal animations, the video-resume player swap |
| **Google Fonts** | Sora for headings, Inter for body text |
| **GitHub Pages** | Hosting, straight from the `main` branch |

## 📦 Dependencies

**Nothing to install.** There is no `package.json`, no bundler and no build step. Tailwind and the
fonts load from a CDN at runtime, so the only requirement is a browser.

Running it locally needs nothing either — though a small static server is nicer than opening the
file directly, and Python already ships with one.

## 🚀 Running it locally

```bash
git clone https://github.com/Israt28jahan/portfolio.git
cd portfolio
```

Then either open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

and visit http://localhost:8000

## 📁 Structure

| Path | What it is |
| --- | --- |
| `index.html` | Home — hero, about, skills, education, experience, projects, learning log, video resume, blog, contact |
| `projects/` | One detail page per project: stack, description, live and repo links, challenges, future plans |
| `blog/` | Long-form posts |
| `assets/` | Photo, resume PDF, project screenshots |
| `docs/` | The video-resume script |

## 🤔 Why these technologies

| Choice | Reason |
| --- | --- |
| **No framework** | A portfolio is a handful of mostly static pages. React would add a build step, a dependency tree and a deploy pipeline to solve a problem this site does not have. |
| **Tailwind via the CDN, not a build** | I wanted to be able to open `index.html`, change a class and refresh. The moment it needs `npm run build` I stop editing it, and a portfolio nobody edits goes stale. |
| **Vanilla JavaScript** | The three interactive pieces are a menu toggle, a scroll-spy and a reveal animation. Each is about ten lines. A library for that is more code to understand, not less. |
| **GitHub Pages** | Free, no server to keep awake, and deploying is `git push` — which also means the repo and the live site can never drift apart. |
| **`IntersectionObserver` over a scroll listener** | A scroll handler fires hundreds of times a second and has to be throttled by hand. The browser already has an API that calls back only when something actually enters the viewport. |

## 🧗 Challenges I faced

**Anchor links landed under the sticky nav.** Clicking "Skills" scrolled the heading to the very top
of the viewport — directly behind the fixed navbar. The fix was one line, `scroll-padding-top: 80px`
on `html`, which I did not know existed until I went looking for why putting a margin on every
section felt wrong.

**The reveal animation hid everything on first paint.** My sections start at `opacity: 0` and fade in
when observed. On a slow connection the JavaScript ran late, so for a moment the page was a blank
dark rectangle. I now start observing as soon as the DOM is parsed rather than on `window.onload`,
so the first screen is already visible.

**A vertical video in a horizontal player.** I recorded the video resume on a phone, held upright.
The player was a 16:9 box, so the video sat in the middle with large black bars either side.
Swapping the wrapper to a centred 9:16 box made it look deliberate instead of broken — a reminder
that the shape of the content has to decide the container, not the other way round.

**Writing honestly about my own level.** The hardest part was not code. My first skills section said
"Advanced" next to React, which was not true and would have collapsed at the first interview
question. Rewriting it as solid / comfortable / learning felt like losing something, and it is the
change I am most glad I made.

## 🔗 Links

| | |
| --- | --- |
| 🌐 Live site | https://israt28jahan.github.io/portfolio/ |
| 🎟️ Event & Ticket Booking API | https://github.com/Israt28jahan/my-ticket-booking |
| 🧠 Memory Hierarchy Simulator | https://github.com/Israt28jahan/memory-hierarchy-simulator |
| 🗄️ EventHive database | https://github.com/Israt28jahan/eventhive-sql |
| 📄 Resume | https://israt28jahan.github.io/portfolio/assets/Israt-Jahan-Resume.pdf |
| 👤 Author | [Israt Jahan](https://github.com/Israt28jahan) · [LinkedIn](https://www.linkedin.com/in/israt-jahan-ml) |
