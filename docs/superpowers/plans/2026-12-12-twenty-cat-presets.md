# Twenty cat presets implementation plan

User selected expansion of the existing ten meme templates to twenty; preserve the original ten and UI style.

- Verify ten additional static cat templates against their official Imgflip template pages, fetch assets and inspect actual decoded dimensions and appearance.
- Extend src/lib/memes/templates.ts with verified URLs, dimensions and image-specific caption guidance; retain fallback and untrusted-URL protections.
- Add an additive migration extending public.valid_meme_template with exactly the same ten trusted URL triples. Preserve old templates, upload rules and permissions. Verify SQL acceptance/rejection with PGlite using all twenty catalog entries.
- Run meaningful catalog/trust-boundary tests, existing consumer tests, lint and build. Review the full diff.
- Apply only the additive validation migration through the existing project-owner session; deploy exact commit to the same Consumer Vercel project. Verify twenty selector options, previews, existing posts and a real new-template generation/publication if needed. Record new commit-specific URL and callback status.

Constraints: no generated substitute assets, broken images, GIFs or placeholder metadata; no original template removal; no auth weakening or fake provider logs. Preserve the current Admin app and existing posts. Use the established cream/forest/gold styling without redesigning the selector.
