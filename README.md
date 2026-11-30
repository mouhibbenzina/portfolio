# Portfolio — Mouhib Benzina

Personal portfolio of **Mouhib Benzina**, full-stack developer and computer-science student at ISET de Zaghouan. Built with Next.js 16, React 19, TypeScript and Tailwind CSS, with a dark/light theme, EN/FR switching, a client brief form and a projects grid that syncs public repositories from the GitHub API.

**Live:** https://mouhib-benzina-mouhibbenzinas-projects.vercel.app

---

## Features

- **Featured projects** — curated cards for ClickTN, ZribaIQ, CleanTun and Club Africain App, each with a custom cover, stack tags and links.
- **GitHub auto-sync** — public repositories are fetched and rendered automatically, with a short description, language and topics.
- **Bilingual** — full English and French copy through a single i18n dictionary.
- **Dark / light theme** — persisted preference, no flash on load.
- **Client brief form** — structured project request with validation.
- **Responsive layout** and subtle motion throughout.
- **CV page** and printable version linked from the header.

---

## Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router) |
| UI | React 19, TypeScript, Tailwind CSS 4 |
| Motion | Framer Motion |
| Data | GitHub REST API (server-side fetch, revalidated) |
| Deployment | Vercel |

---

## Getting started

```bash
git clone https://github.com/mouhibbenzina/portfolio.git
cd portfolio
npm install
npm run dev        # http://localhost:3000
```

### Environment

Create `.env.local` if you want to raise the GitHub API rate limit:

```env
GITHUB_TOKEN=ghp_your_token_here
```

The token is optional: unauthenticated requests work but are limited to 60 requests per hour. Never commit `.env.local`.

### Scripts

| Command | Description |
|---|---|
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | ESLint |

---

## Project structure

```text
src/
├── app/                  # App Router pages, layout, metadata
├── components/           # Sections, cards, theme and language switchers
└── lib/
    ├── data.ts           # Featured projects, skills, certificates
    └── i18n.ts           # EN / FR dictionary
public/                   # Covers, certificates, CV assets
```

To add a featured project, append an entry to `featuredProjects` in `src/lib/data.ts` and provide a cover in `public/`. Remaining public repositories appear automatically through the GitHub sync.

---

## Deployment

Push to `main` and Vercel builds automatically. Set `GITHUB_TOKEN` in the project's environment variables. The site is fully static except for the revalidated GitHub fetch.

---

## License

Personal project — content and design © Mouhib Benzina.
