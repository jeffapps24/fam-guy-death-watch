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

## Verify connections and select clips

- For every newly reported notable death, search all eight sources before ruling anyone out or selecting a clip. Check Family Guy Wiki (Fandom), IMDb credits, Yarn (GetYarn), Clip.Cafe, YouTube, Springfield Scripts (springfieldspringfield.co.uk), Wikipedia guest and episode lists, and r/familyguy. Search aliases, character names, transcript mentions and relevant song titles. Record which sources were checked or inaccessible in working notes. Retry incomplete searches on subsequent runs. Never treat blocked access as a negative result.
- Include guest voices, self-appearances, portrayals, impersonations, cutaways, spoken references, archival footage, identifiable unnamed visual cameos, and verified music uses or parodies. Require evidence tying the specific person to the episode. Distinguish a portrayal from a performance and an original recording from a parody. Do not infer a connection from a resemblance, common name or band membership alone.
- Confirm identity, age and date of death against an official statement or reputable obituary and seek independent corroboration. Verify the connection separately using the episode itself, official credits or other primary evidence where available. Otherwise require two independent reliable sources. Use fan posts and search snippets as leads only. Resolve discrepancies before publication. Keep evidence links and match episode title, season, episode number and scene to the clip.
- Compare clips across providers. Choose the exact, most complete relevant scene from setup through punchline and reaction. Favor uninterrupted footage, clear original audio, good picture and reliable playback. Prefer official sources when comparable. A complete scene beats a short excerpt or a longer unrelated compilation. Use a precise start time where supported. Check playback, boundaries, thumbnail, direct link and website embed where possible. Link the thumbnail and play button to the same scene. Label excerpts, blocked playback and unverified details accurately. Never invent a clip or substitute a search page or unrelated thumbnail. If no clip is verified, report that clearly and provide the verified episode source.

## Avoid duplicate alerts

- The existing hourly ChatGPT task handles alerts for Jeff, Casey and confirmed Groups.io subscribers. Routine website edits and historical backfills must not trigger email. Do not create a second tracker or send separate alerts unless Jeff explicitly requests it.
- For authorized new alerts, check the live archive and prior sends first. Use the approved format with the quip, death date and age, episode and scene, clickable video thumbnail with play button, obituary and site link. Keep email addresses and credentials out of the repository.
