# 11ty Agency Starter

A minimal agency site starter built with [Eleventy](https://www.11ty.dev/) and [Tailwind CSS](https://tailwindcss.com/).

## Structure

```
11ty-agency-starter/
├─ package.json
├─ .eleventy.js
├─ tailwind.config.js
├─ postcss.config.js
├─ README.md
└─ src/
   ├─ _data/          # Global data (site.js)
   ├─ _includes/      # Layouts and components
   ├─ assets/css/     # Styles (Tailwind)
   ├─ index.njk       # Homepage
   ├─ team/           # Team section
   └─ blog/           # Blog with posts
```

## Setup

```bash
npm install
```

## Development

```bash
npm run build:css   # Compile Tailwind (run once or when CSS changes)
npm run start       # Serve site at http://localhost:8080
```

## Build

```bash
npm run build:css
npm run build
```

## Customize

- **Site data:** Edit `src/_data/site.js` for name, description, and URL.
- **Layout:** Modify `src/_includes/layouts/base.njk` and `src/_includes/components/header.njk`.
- **Styles:** Use `src/assets/css/main.css` and Tailwind classes in templates.
- **Blog:** Add `.md` files in `src/blog/` with `title` and `date` in front matter.
