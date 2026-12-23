# Centro Medico Agliana

[Live website](https://www.centromedicoagliana.it) · [Browse specialties](https://www.centromedicoagliana.it/specializzazioni)

The public website of a medical centre in Agliana, Italy. Visitors can filter specialists by specialty, see which services they offer and find the contact or booking options available for each specialist.

## How the site works

Most pages are informational, so **Astro builds the site as static HTML**. Small browser scripts handle the mobile menu, filters and carousels. The UI uses TypeScript and Tailwind CSS.

A single data source drives the directory and individual profiles. Adding a specialist requires a record and a photo, with no separate page to maintain.

1. An Astro Content Collection loads [the specialist directory](src/db/data.json). Its [Zod schema](src/content.config.ts) validates contact formats, checks that each ID matches its slug and verifies that the referenced photo exists.
2. [The directory helper](src/lib/doctors.ts) sorts the collection by surname and first name.
3. [The profile template](src/pages/%5Bslug%5D.astro) uses `getStaticPaths()` to generate one page per specialist at `/<slug>`.

The build also generates a sitemap. The site is deployed on Vercel.

## Run locally

Use Node.js 22 (the version used in CI) and npm. From the repository root:

```sh
npm ci
npm run dev
```

Open [localhost:4321](http://localhost:4321). To preview the production build, stop the development server and run:

```sh
npm run build
npm run preview
```

## Update content

| Change                                            | Where to edit                                    |
| ------------------------------------------------- | ------------------------------------------------ |
| Specialist profiles, services and contact options | [src/db/data.json](src/db/data.json)             |
| Specialist photos                                 | [public/doctors-images/](public/doctors-images/) |
| Centre details and canonical URL                  | [src/config/site.ts](src/config/site.ts)         |
| Frequently asked questions                        | [src/data/faqs.ts](src/data/faqs.ts)             |

For a new profile, use the same unique, lowercase, hyphen-separated value for `id` and `slug`. Save the photo as WebP and set `image` to a path relative to `public/`, such as `doctors-images/example.webp`. Keep existing slugs stable because they form public URLs.

Run `npm run check:data` after editing the directory. The [data checks](scripts/check-data.mjs) catch duplicate identifiers, missing or unused photos and unexpected changes to selected public contact details.

## Quality checks

Install Chromium once, then run the full suite:

```sh
npx playwright install chromium
npm test
```

| Command            | What it checks                                                                                                                  |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| `npm run check`    | ESLint, Prettier, directory data, Astro diagnostics, production build and internal links and assets in the generated HTML       |
| `npm run test:e2e` | Playwright tests against the built site in Chromium. Run `npm run build` first and leave port 4321 free for the preview server. |

The [browser tests](tests/smoke.spec.ts) cover key routes, mobile navigation, filtering, carousels, specialist contact options, booking links, social metadata and structured data. They also use axe-core to flag serious and critical accessibility violations.

[GitHub Actions](.github/workflows/quality.yml) runs both checks on pull requests and pushes to `main`.

## Lighthouse results

Local Lighthouse CI runs on 13 September 2026, with mobile simulation and three runs per page. Scores are out of 100.

| Page                   | Performance | Accessibility | SEO |
| ---------------------- | ----------: | ------------: | --: |
| Homepage               |       98–99 |            96 | 100 |
| Specialties            |          98 |            96 | 100 |
| One specialist profile |          99 |            96 | 100 |

These lab scores describe the build tested on that date. They do not measure real-user performance or establish a before-and-after improvement.
