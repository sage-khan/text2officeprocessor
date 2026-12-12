# Remote Sync: Commit and Push as Often as Possible, Interim Results Too

**Standing instruction, 2026-12-01 (Dan):** "the remote should always be synced as often as possible (even the interim results and
runs). I don't want to lose anything in case my system crashes." Applies to this repo, every companion repo and every
`sage-khan` repo. Mirrored in each repo's `.claude/rules/remote-sync-often.md` and in `~/.claude/CLAUDE.md`. Change all together.

## The rule

1. **Small commits, pushed at once.** After every finished step (an edit, a script, a result, a run, a decision, a doc change)
   commit and push it to the working branch. During long work, never go more than about 30 minutes with unpushed work.
   A turn that ends with unpushed commits or uncommitted changes of mine is a defect, unless the push was refused and Dan was told.
2. **Interim results and runs count.** Do not wait for a run to finish or for results to freeze. While a job runs on `veritas`
   or the DGX Spark, copy its small files (log tails, `results.json`, tables, per-item scores, figures, manifests) into the repo
   (for example under `results/interim/<run>/`, replaced by the frozen folder later), then commit and push. Do it again at every
   stage and when the run ends. The server is not a backup.
3. **Large files stay on the server**, but the repo gets a manifest (path, size, SHA-256, how to rebuild) so nothing is untraceable.
   Never commit secrets, API keys, restricted data (NADARA, company data) or anything the repo's release policy forbids.
4. **Plans before runs.** The experiment record entry and any pre-registration are committed and pushed before the run starts,
   so the remote shows what was decided before the results (`experiment-record.md`).
5. **Push to `main`** (Dan, 2026-12-01: no dev branches for small experiment and other non-software work). Dan works on `main`
   and pushes to `main` from here, so `main` is always the current state. Co-authors, and software-type projects with a real
   release flow, may use feature branches; their own gitops note wins for them. Never force-push, rebase over others' commits or
   reset. Pull first, as in "Sync every repo first". If the pull does not fast-forward, stop and tell Dan.
6. **When Dan says "push to remote"**, do exactly this: `git add .`, commit all the files, `git push origin main`, so that
   everything is on GitHub if his system fails (Dan, 2026-12-01). Check what goes out first and hold back, then report, any of
   these: secret-like files (keys, tokens, `.env` with values), files over 50 MB, and, in a repo that is PUBLIC (`gh repo view
   --json visibility`), personal data of other people (CVs, career plans, names with IDs, private emails) and anything not meant
   for publication, unless Dan says to publish it. A PRIVATE repo keeps personal data (rule 10). Without that phrase, in a dirty tree commit only the files I changed
   (`git add <paths>`).
7. **If a push is denied or fails** (permissions, no remote, network), say so in chat at once with the exact message. Do not retry
   by another route to get around it, and do not leave it unmentioned.
8. **No AI attribution** in commit messages (`writing-style.md`).
9. **At the end of every turn that changed files**, run `git status` and `git log @{u}..` and report anything not on the remote.

10. **Private repos keep everything (Dan, 2026-12-03).** "The private repo is meant to have everything so if my system breaks, I
   have a backup." project-veritas and the companion paper and experiment repos are private and hold everything: email trails
   with addresses, collaborators' details, attachments, drafts. Nothing is held back from them for privacy; only secrets and
   restricted data (NADARA, company data) stay out, as in rule 3. Public versions are separate repos (the `ipmlab-ugr` release
   copies of papers, and public tools such as veritas-aidb or FaroCast/farocast) and are prepared on their own.
