# Business Analyst Portfolio · Harsh Kumar

**Live site: [harshvardan23.github.io/Harsh_business_analyst_portfolio](https://harshvardan23.github.io/Harsh_business_analyst_portfolio/)**

A one-page portfolio for Business Analysts and Data Analysts. It shows real dashboards instead of a list of skills. It's a single HTML file, needs no coding to edit, and is hosted free on GitHub Pages.

![Demo of the portfolio](demo.gif)

> Came here from my reel? There are two ways to build your own below. **Option A** takes about an evening and needs no code.

---

## What's inside

| Section | What it does |
| --- | --- |
| **Intro** | Name, one-line pitch, photo with floating tool icons, key numbers |
| **Projects** | One project at a time in a slider. Every dashboard opens full size (⤢ Enlarge) and has its own case study page |
| **Experience** | Company tabs with logos, impact numbers and the skills taken from each role |
| **Skills** | Top 5 skills with where you used them, then grouped tools |
| **Journey** | A road timeline from college to today, with a car visitors can drag |
| **Education** | Degrees with animated score rings, plus certificates |
| **Content** | Your Instagram or YouTube posts with view counts (optional) |
| **Contact** | Email with a copy button, LinkedIn, GitHub, Instagram and a **Download CV** button |

It also works on phones, has no frameworks or build step, and costs ₹0 to host.

---

## Option A: Build your own with Claude (recommended)

This is how I built mine. Claude writes the whole site from your CV, one section at a time, and asks you questions as it goes.

**You'll need:** your CV as a PDF, one good photo, screenshots of your dashboards or projects, and links to your projects.

1. Open [claude.ai](https://claude.ai) and attach your CV.
2. Paste the prompt below and fill in the brackets.
3. Answer Claude's questions and check each section in the preview.
4. When you're happy, follow **Put it online** below.

```text
I want to build a personal portfolio website to share with recruiters along with my CV.

About me:
- Name: [your name]
- Target roles: [e.g. Business Analyst, Data Analyst]
- My CV is attached. Use it as the source for every fact, date and number.

How I want to work:
1. Build the site ONE section at a time, in this order:
   Intro (hero + key stats) > About me > Projects > Experience > Skills and tools > Journey > Education > Contact
2. Before each section, ask me your questions ONE at a time. Don't guess facts.
3. Show me every change in a live preview first. I'll say when it's approved.
4. Keep a backup of the previous version before every change.

Design:
- Colours and feel inspired by [a website you like]. Pick one palette and keep it everywhere.
- One strong serif font for headings and numbers, a clean sans-serif for body text (Google Fonts).
- It must look great on phone as well as desktop.
- Keep the page short: use sliders, tabs and horizontal scrolling instead of long lists.

Sections:
- Projects: one project at a time in a slider with arrows, my real screenshots with an Enlarge option, what I built, the tools and the impact.
- Experience: one company at a time with company tabs, impact numbers and skills from each role.
- Journey: an interactive timeline of my education and jobs.
- Contact: email with a copy button, LinkedIn, GitHub and a Download CV button.

At the end, help me host it for free on GitHub Pages, step by step.

Start by asking me your first question.
```

> Want it to look like this one? Add: *"Use https://harshvardan23.github.io/Harsh_business_analyst_portfolio/ as the reference for layout and features."*

---

## Option B: Start from this code

1. Click **Use this template** (or **Fork**) at the top of this page.
2. Name the new repository **`yourusername.github.io`** (use your own GitHub username, in lowercase).
3. Replace the content with yours. The table below shows where everything is.
4. Follow **Put it online** below.

### Where to change what

Everything lives in `index.html`. Open it on GitHub (the ✏️ pencil icon) and use **Ctrl + F** to find these:

| To change | Search for |
| --- | --- |
| Name, pitch line, buttons | `<h1>` |
| Numbers under the intro | `const stats` |
| About me text | `id="about"` |
| Projects (title, text, images, tools) | `const projects` |
| Jobs | `const jobs` |
| Top 5 skills | `const top5` |
| Skill groups | `const skGroups` |
| Journey stops | `const journey` |
| Education | `const edu` |
| Instagram reels | `const reels` (or delete the Content section) |
| Email, LinkedIn, GitHub, Instagram | `id="contact"` |
| Colours | `:root` (the `--acc` gold and `--ink` navy) |

### Files to replace with your own

| File | What it is |
| --- | --- |
| `person.png` | Your photo (a transparent background looks best) |
| `Harsh-Kumar-CV.pdf` | Your CV. Rename it, and update the name in the Download CV button |
| `img/` | Your dashboard screenshots, plus `img/logos/` for company logos |
| `img/reels/` | Covers of your posts (only if you keep the Content section) |

Keep images under about 500 KB each so the site loads fast on phones.

---

## Put it online (free, about 2 minutes)

1. Your repository must be named **`yourusername.github.io`**.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, pick **Deploy from a branch**, then **main** and **/ (root)**, and click **Save**.
4. Wait about a minute, then open `https://yourusername.github.io`.

To update the site later, edit or upload the files on GitHub. It refreshes itself within a minute.

---

## Please don't reuse my personal content

The **code and layout are free to use** (MIT licence, see `LICENSE`). My photo, CV, company logos, dashboard screenshots and personal details are mine, so please replace all of them before you publish.

---

## Credits

Built by **Harsh Kumar**, Business Analyst, with [Claude](https://claude.ai).

- Instagram: [@datadudeharsh](https://www.instagram.com/datadudeharsh/) (SQL, Excel and dashboard tips)
- LinkedIn: [harsh-kumar-99263b283](https://www.linkedin.com/in/harsh-kumar-99263b283/)

If this helped you, **⭐ star this repo** and tag me when your portfolio goes live. I'd love to see it.
