# minimaz website

Website for the minimaz static-site toolkit, built with `@minimaz/sitekit`. Content comes from `minimaz-monorepo` (packages, versions, commands, status).

## Placeholders to settle before launch

- `output.replace` in `minimaz.config.json`: `__SITE_URL__` and `__SITE_DOMAIN__` assume `minimaz.zellerindustries.com`; `__GITHUB_URL__` and `__NPM_URL__` point at the org and the sitekit package.
- `__ROBOTS__` is `noindex, nofollow`. Flip it to `index, follow` and update `src/public/robots.txt` at launch.
- `robots.txt`, `sitemap.xml` and `llms.txt` are copied raw, so they hold the literal domain.
- No `security.txt` yet: it needs a contact address.
- Package versions and commands are copied by hand from `minimaz-monorepo/.claude/status.md`; refresh them on each release.
