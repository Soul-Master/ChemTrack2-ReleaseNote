# AGENTS.md

This repository publishes release notes for ChemTrack & WasteTrack.

## File layout

- Save each release note as `docs/release-note-v<version>.md`.
- Put its screenshots and other supporting assets in `docs/v<version>/`. Use descriptive filenames and relative links from the release note.
- Keep the notes in plain Markdown so they render in GitHub and Markdown previews. Use headings, lists, and Markdown image syntax.

## Writing release notes

- Write for application administrators. Focus on what they see, what they can do, and what they need to know to interpret results or change their workflow.
- Compare the target release with the previous release tag in the application repository. Use commit messages to find candidate changes, then verify the final behavior against the code or running app. Check the tagged contents for changes that were already released under a different commit.
- Group user-visible changes by workflow. Use the same format for each change and describe it once.
- Give each change a short, action-led heading in the style of a commit subject. Say what changed using terms administrators recognize.
- Show the release version only in the top-level heading. Omit version numbers from section headings, body text, screenshot labels, captions, and alt text. Keep versioned filenames and asset paths as specified above.
- Use the labels people see in the app. Explain what changed, who is affected, and any material conditions or limitations. Include administrative changes when they affect how someone manages the system.
- End each change with a link to the relevant production page or workflow. Use the page name as it appears in the app, in the language of the note. Keep the link text to the page name and omit action verbs such as “Open” or “View.” Use an absolute URL starting with `https://chemsafe.chula.ac.th/CTWT2026/`. Verify the destination before publishing. For a change without its own page, link to the closest relevant workflow or the application home page.
- Keep commit hashes, build and test details, implementation details, and internal refactoring in the verification work. Describe deployment status only when it has been verified.

## Screenshots and verification

- Open the running local app at `http://localhost:5173/CTWT2026/` in the Codex integrated browser to verify the workflow and capture screenshots.
- For every change to an existing UI, include a **Before** screenshot from the previous release tag and an **After** screenshot from the target build. Capture the same workflow with comparable sample data, viewport, language, and theme. Include additional **After** screenshots when the change introduces distinct states readers need to see.
- Use exactly **Before** or **After** as the screenshot label. Put any description that distinguishes screenshots in the caption or alt text.
- Highlight the affected control, text, or result in each screenshot without obscuring nearby labels. Give each image a short caption and descriptive alt text that explain what to compare. For a new workflow with no previous screen, show the target build and explain how to reach the workflow.
- Use sample data or crop out personal information and internal identifiers before publishing. Keep enough surrounding UI for readers to recognize the screen.
- Use one representative screenshot when multiple reports show the same footnote. Recapture it when the wording changes.
- Check that every image link resolves and that the screenshots show the behavior described. Keep each release's supporting assets with its note.
