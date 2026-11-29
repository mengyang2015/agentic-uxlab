# Initial QA (November 15, 2026)

Verified before handoff:

- All internal links, scripts, images, and CSS files resolve to existing files.
- The original lifecycle SVG is byte-identical to the supplied SVG. SHA-256:
  `f6911d217f51d065b49dfbcf5c2b6168d3dcd7b95652eea3a4232dd7d9bcc2c2`
- Home, About, Framework, Articles, founding article and Style Guide render at 1440px desktop and 390px mobile widths without horizontal overflow of the document.
- Every page has one H1 and four shared navigation links.
- Mobile menu open/close works.
- Original SVG focus + Enter opens the enlargement dialog. Escape closes it.
- No JavaScript errors in the self-contained browser render test.

Environment limitation: browser navigation to local HTTP/file URLs was blocked by administrator, so visual verification was performed by inlining the project's unchanged CSS/JS/SVG into the browser test pages. Link destinations were also checked directly on disk. This **does not replace** a public-hosting test.

Still needs verification after deployment: actual URLs, external fonts, browser/device compatibility, screen-reader usability, and site analytics/newsletter configuration if added.

## Article 02 publishing checks (November 29, 2026)

- Imported the author's article HTML, Markdown source, diagram PNG, and updated Articles index from `0-Agentic UX/agentic-uxlab` without changing their contents.
- Preserved existing GitHub deployment details in README while adding article 02 details.
- All seven HTML pages passed internal link, fragment, local asset, and single-H1 checks. Shared JavaScript syntax and Git whitespace checks passed.
- New article rendered at 390px, 768px, and 1440px with no document-level horizontal overflow. The chart scrolls within its own frame on mobile.
- The diagram loaded, keyboard Enter opened its viewer, Escape closed it, and mobile navigation opened and closed. No browser console errors were recorded during these checks.
- Both cited Anthropic README paths were accessible through GitHub. The source directory exists as their parent path.
- Original lifecycle SVG checksum remains `f6911d217f51d065b49dfbcf5c2b6168d3dcd7b95652eea3a4232dd7d9bcc2c2`; new PNG matches the supplied file byte-for-byte.
- Screenshots: [Articles before](docs/qa/2026-11-29/articles-before.jpg), [Articles after](docs/qa/2026-11-29/articles-after.jpg), [article desktop](docs/qa/2026-11-29/article-desktop.jpg), [article mobile](docs/qa/2026-11-29/article-mobile.jpg).

Scope: existing design and authored text preserved. Verification used the local HTTP preview in the in-app browser; screen-reader testing and a full browser/device matrix were not performed. Public-hosting verification follows deployment.
