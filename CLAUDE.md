# Editing Wire Docs

Use the existing page and nearby guides as the style reference. For a command or API correction, change the smallest passage that makes the walkthrough work.

- Keep the section order, numbered steps, example accounts, sample commands and expected output. Preserve callouts, screenshots, code titles, line numbers and highlighting. Update highlighted ranges when lines move.
- Fix stale examples in place. Keep a working alternative when behavior differs by version. Label historical screenshots or flows and replace exposed credentials with safe placeholders or prompts.
- Check prerequisites and commands in sequence against the relevant code, published package and target deployment. Separate local, testnet and production behavior. Treat planning notes as background.
- Compare the final diff with the base for lost examples and anchors. Build with Node 24, `npm ci` and `npm run build`. Check changed links, rendered examples and the documented results. State which steps were verified only from source.

Keep restructuring and dependency changes separate from factual corrections.
