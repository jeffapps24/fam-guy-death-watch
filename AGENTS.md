# Family Guy Death Watch

These instructions apply to Claude, ChatGPT and Codex. Keep AGENTS.md and CLAUDE.md identical when updating the shared rules.

## Work together safely

- Treat the GitHub default branch as the source of truth. Read the latest affected files before editing. The archive lives in index.html and GitHub Pages serves the site. Keep it public without a login. Keep Google Sheets and Apps Script out of the workflow.
- Make focused changes. Preserve other contributors' work and unrelated local edits. Review the diff and recheck the remote before publishing. Use the current file SHA or a normal fast-forward push. If the file changed, reread it and apply your edits to the new version. Never force-push. Ask Jeff about incompatible edits.
- When asked to publish, commit with a descriptive message. Verify the committed files on GitHub. For site changes, check the affected entries, counts, sorting, search, watch list and relevant clips at https://jeffapps24.github.io/fam-guy-death-watch/ after deployment. Report any checks still pending.

## Maintain the archive

- Cover deaths since the 1999 premiere. Include verified guest roles, portrayals, impersonations, cutaways and named references. Check aliases and both lists before adding a person. Show newest deaths first.
- Confirm the death, date and age with reliable reporting or an official statement. Verify the Family Guy connection independently. Include episode and scene details where available. Keep source links. Leave uncertain claims unpublished.
- ChatGPT (including Codex) writes and revises all quips for the website and email alerts. Claude should preserve existing quips verbatim and list any missing quips or suggested reviews by celebrity name in its handoff to Jeff. Leave new quips blank for ChatGPT and keep placeholders off the public site.
- ChatGPT should write one short, dark, celebrity-specific joke. Aim for a delayed punchline like the Alex Trebek entry. Skip generic death puns and explanations.
- Prefer an exact playable Clip.Cafe embed. Use Yarn or YouTube when they offer a better match. Check the scene, playback and direct fallback link. Flag missing or blocked clips honestly. Never invent IDs or count a search page as a playable clip.

## Avoid duplicate alerts

- The existing hourly ChatGPT task handles alerts for Jeff and Casey. Routine website edits and historical backfills must not trigger email. Do not create a second tracker or send separate alerts unless Jeff explicitly requests it.
- For authorized new alerts, check the live archive and prior sends first. Use the approved format with the quip, death date and age, episode and scene, clickable video thumbnail with play button, obituary and site link. Keep email addresses and credentials out of the repository.
