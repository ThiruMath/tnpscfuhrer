# TNPSC Fuhrer — tnpscfuhrer.in

A maths-focused learning platform for TNPSC (Tamil Nadu Public Service Commission) aspirants, built and maintained by Thirumurugan, a Mathematics Subject Matter Expert (M.Sc. Mathematics).

**Live site:** https://tnpscfuhrer.in/

## What's here

- **Study notes and syllabus material** for TNPSC exams, organised by topic
- **Previous Year Questions (PYQ)** collections (`PYQ/`, `pyq-sources/`)
- **Syllabus references** (`Latest_syllabus/`, `Syllabus_Page/`)
- **Tamil literature content** supporting the General Tamil portion of the syllabus
- Content-processing scripts (OCR extraction, PDF splitting, notes processing) that turn source material into structured web content, with AI-assisted generation via Google Gemini (`generate_content.mjs`, `process-notes.mjs`)

## Tech stack

- [Astro](https://astro.build/) 5 with MDX and React components
- TypeScript
- Deployed on Cloudflare (Wrangler / `@astrojs/cloudflare`)
- RSS and sitemap generation

## Running locally

```bash
npm install
npm run dev      # local development server
npm run build    # production build
npm run preview  # build + preview with Wrangler
npm run deploy   # build + deploy to Cloudflare
```

## About

Created by [Thirumurugan](https://github.com/ThiruMath) — Mathematics SME designing maths content and assessments, with a background in data science (Python, SQL, ML). Also on [LinkedIn](https://www.linkedin.com/in/thirumuruganmath/).
