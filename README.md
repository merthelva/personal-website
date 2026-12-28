# Mert Helvacı — Personal Website

A single-page portfolio and CV site with about, experience, skills and contact sections, plus light and dark themes. Built with [Astro](https://astro.build) as a static site and hosted on Vercel.

**Live:** https://www.merthelvaci.space

![Home page in dark theme](docs/screenshot.png)

## Run locally

Requires Node.js 22.12.0 or newer.

```sh
npm install
npm run dev
```

| Command           | Action                                    |
| :---------------- | :---------------------------------------- |
| `npm run dev`     | Start the dev server at `localhost:4321`  |
| `npm run build`   | Build the production site into `dist/`    |
| `npm run preview` | Serve the built site locally              |

## Where to edit content

All content is written directly in the components. There is no CMS or data folder.

| To change                          | Edit                                                          |
| :--------------------------------- | :------------------------------------------------------------ |
| Name, title, tagline               | `src/components/Hero.astro`                                   |
| Bio and stats                      | `src/components/About.astro` (`stats` list)                   |
| Job history                        | `src/components/Experience.astro` (`jobs` list)               |
| Skills                             | `src/components/Skills.astro` (`categories` list)             |
| Email address                      | `src/components/Contact.astro` (`email`)                      |
| Search and social preview metadata | `src/layouts/BaseLayout.astro`                                |
| Colors and design tokens           | `src/styles/global.css`                                       |
| Site address (social preview URL)  | `astro.config.mjs` (`site`)                                   |
| Profile photo                      | `public/avatar.jpeg`                                          |

Some facts appear in more than one place. When they change, update all of them:

- **Years of experience:** `About.astro` (bio and stats) and `BaseLayout.astro` (description).
- **Name, job title, email, profile links:** also repeated in the structured data block in `BaseLayout.astro`.

### Updating the CV

Replace `public/cv/MERT HELVACI CV.pdf`, keeping the same filename. If you rename it, update the link in both `Hero.astro` and `Contact.astro`.

## Project structure

```text
public/           Files served as-is (photo, font, CV)
src/
├── components/   One component per page section, plus header, footer and theme toggle
├── layouts/      BaseLayout.astro: page shell and metadata
├── pages/        index.astro: the only page, assembles the sections
└── styles/       global.css: font, color tokens, shared styles
```
