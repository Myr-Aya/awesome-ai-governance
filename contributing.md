# Contributing

Thanks for helping keep this list useful and current. This is a curated list, so additions are held to the same bar as everything already here.

## What belongs here

Frameworks, standards, regulatory instruments, and tools that an enterprise governance, risk, security, or compliance team can operationalize for AI. Every candidate should meet the five filters described in [Selection Criteria](README.md#selection-criteria):

1. Operational relevance to enterprise AI deployers.
2. Institutional authority or widespread adoption.
3. Functional coverage across the AI GRC operating model.
4. Geographic relevance, global-first.
5. Currency and active maintenance.

Please do not submit general-purpose cybersecurity frameworks not adapted for AI, vendor product documentation, academic preprints without practitioner adoption, or national AI strategy and vision documents.

## How to add an entry

1. Fork the repository and create a branch.
2. Add your entry to the domain section it best fits, keeping the existing order and style.
3. Use this format, linking to the primary source rather than a blog post about it:

   ```
   - [Name](https://example.com) - One concise sentence describing what it is.
   ```

4. Keep the description to a single sentence. Start it with a capital letter and end it with a period. No marketing language.
5. If your entry spans several domains, pick the one where a practitioner would look for it first.
6. Run the linter (see below) and make sure it passes.
7. Open a pull request that explains why the entry meets the selection criteria.

## Linting

This list follows the [Awesome](https://github.com/sindresorhus/awesome) guidelines and is checked with [awesome-lint](https://github.com/sindresorhus/awesome-lint):

```
npm install
npm test
```

or, without installing anything:

```
npx awesome-lint
```

## Updating existing entries

When a framework publishes a new version, update the name, link, and description in place rather than adding a duplicate. Remove entries that have been superseded or abandoned.
