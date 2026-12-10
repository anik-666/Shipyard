Entries so far (Week 1, Step 1)

Step 3: Makefile. No entry was required. Optionally, note that make test stopped with Error 5 before any tests existed, and that a non-zero exit is what will fail CI in Week 2.

Step 4: pre-commit config.

Whether pre-commit autoupdate changed any of your hand-picked rev tags (from git diff .pre-commit-config.yaml), and if so, why. Usually a newer release came out, or you had copied a pre-release.

Step 6: gitleaks proof.

The date and the gitleaks version (the rev you pinned).
The command you ran and the rule ID that fired (aws-access-token).
That AKIAIOSFODNN7EXAMPLE was not caught, and why (it's allowlisted).
A link to config/gitleaks.toml at your pinned tag, where you checked the rule's regex, entropy and allowlist.

Step 7: branch protection.

That you used a ruleset rather than classic branch protection, and why: no bypass by default.
The exact error text from the rejected direct push (the GH013 repository rule violation).
The decision to set required approvals to 0, and the reason: GitHub won't let you approve your own PR.

Step 8: the Check.

That the guide's "Do not allow bypassing the above settings" checkbox (classic protection) maps to an empty bypass list in a ruleset.

Each answer below has three parts:

Answer: what you say in the first 20–30 seconds.
Go deeper: the points that show you understand it beyond the definition.
From my build: something you actually saw. Ending on your own evidence is what separates an engineer from someone reciting docs.

Rehearse them, then close this and answer out loud.

Step 3: Makefile
Q1. Why does cd src on one recipe line not affect the next line?

Answer: Make runs each recipe line in its own shell process, using /bin/sh -c per line. A cd, an exported variable, or any other shell state dies with that process, so the next line starts fresh in the original directory. To keep state across commands, put them on one line joined with &&, or use make -C dir.

Go deeper:

Use &&, not ;. With cd build; rm -rf *, a failed cd still runs rm in the wrong directory. With &&, the failure stops the chain.
GNU Make has .ONESHELL: to run a whole recipe in one shell. It's rarely worth the surprise for other readers.
The same pattern appears elsewhere:
Each Dockerfile RUN is a new shell, which is why you persist variables with ENV, not export.
Each GitHub Actions step is a new shell, which is why you write to $GITHUB_ENV to pass values between steps.

From my build: lint chains ruff check and ruff format --check with && on one line, so a lint failure stops the target before formatting is checked.

Q2. What happens without .PHONY if a file called lint exists?

Answer: Make assumes a target is a file it's supposed to build. If a file named lint exists and has no newer prerequisites, Make decides it's up to date and runs nothing. The dangerous part is that it prints "up to date" and exits 0, so CI would report lint as passed without linting anything. .PHONY declares the target an action rather than a file, so it always runs.

Go deeper:

.PHONY also skips Make's implicit-rule search, which is slightly faster.
A realistic collision: a directory named test or build silently breaking make test or make build.
This is a "silent success" failure, the worst kind in CI. A check that can pass without running is worse than no check, because it creates false confidence.

From my build: I ran touch test, then make test printed "'test' is up to date" and did nothing. With .PHONY, it ran pytest.

Q3. Why does down use -v, and when would that hurt you?

Answer: -v removes the named volumes along with the containers, including the Postgres data volume. I want that because the Postgres image only runs the scripts in /docker-entrypoint-initdb.d when its data directory is empty. A clean volume means schema changes apply, and every make up starts from a known state, the same as CI. It hurts when the local data matters to you: test orders you were debugging, or data that took time to seed. They're gone, with no confirmation prompt.

Go deeper:

The underlying concept is that container lifecycle and data lifecycle are separate. Containers are disposable; volumes are state.
Plain down keeps volumes. stop keeps containers too.
A safer design splits the commands: down keeps data, and a separate clean or nuke target is clearly destructive. The full brief has exactly that with make nuke.
In production, the same lesson becomes: stateful data never lives inside the thing you redeploy.

From my build: after editing sql/001_init.sql, the change only applied after make down (with -v); a plain restart kept the old schema.

Q4. Why does CI call make test instead of pytest directly?

Answer: So there's one definition of "run the tests", used both on my laptop and in CI. If CI had its own copy of the pytest command, the two would drift: someone adds a flag locally and CI never gets it. With make test in both places, a red CI run can be reproduced locally with the exact same command, and changing test flags is a one-line change in one file.

Go deeper:

The CI YAML stays thin and mostly about orchestration. That makes moving to another CI system cheap: the brief later reproduces the pipeline in Jenkins using the same targets.
The Makefile becomes the documented interface of the repo. A new person reads one file to know how to build, test and run.
Tradeoffs:
Make must exist on the runner (it does on GitHub's Ubuntu runners).
Make hides commands unless echo is left on, so I keep it on for readable CI logs.
Make is awkward for Windows-only developers.

From my build: make test before any tests existed exited with Error 5 (pytest's "no tests collected"). That non-zero exit is exactly what fails a CI job.

Step 4: pre-commit
Q5. Where does the hook actually live, and why must every fresh clone run pre-commit install?

Answer: pre-commit install writes a script to .git/hooks/pre-commit. Git runs that script before each commit, and it calls pre-commit with my config. The config file is committed, but .git/ is never transferred by a clone, and that's deliberate. Hooks run arbitrary code on your machine, so if cloning a repo installed hooks, cloning would be remote code execution. Every clone has to opt in.

Go deeper:

The hook tools are cached per machine in ~/.cache/pre-commit, which is why the first run is slow.
Ways to make installation reliable:
make bootstrap runs pre-commit install.
git config core.hooksPath can point at a committed folder, but that still needs a per-clone opt-in.
Because installation can't be forced, local hooks are a convenience. Enforcement has to happen in CI (see Q8).

From my build: I checked ls .git/hooks/pre-commit before the gitleaks test. In a fresh clone without pre-commit install, the fake key commits without complaint.

Q6. Why pin rev instead of tracking the latest version, and what does --freeze add on top?

Answer: Pinning makes the checks reproducible. Everyone and CI run the same ruff and gitleaks versions, so a check result depends on my code, not on the day I ran it. Without pinning, a new ruff release with a new rule could fail my commits with no code change. It also gives a supply-chain buffer: a compromised release doesn't reach me automatically. Upgrades become deliberate PRs via pre-commit autoupdate or Renovate, which I review.

--freeze goes further and pins to the full commit SHA instead of the tag. A tag is just a movable pointer: the maintainer, or an attacker with their access, can point it at different code. A SHA identifies the content itself and can't be changed.

Go deeper:

Moving tags is a real attack. In March 2025, the tj-actions/changed-files GitHub Action was compromised: its version tags were repointed to a malicious commit that leaked CI secrets into logs. Everyone pinned to a tag ran it; anyone pinned to a SHA didn't.
It's the same principle three times in this project:
pre-commit revs pinned to SHAs
GitHub Actions pinned to SHAs
container images deployed by digest, never :latest

From my build: I set the revs by hand from the Releases pages, ran autoupdate, and compared with git diff (record whether it changed anything).

Q7. A fixer hook "failed" but your code is fine. What happened, and what do you do?

Answer: Hooks like trailing-whitespace, end-of-file-fixer and ruff-format fix the file and then report failure. pre-commit fails any hook that modifies files. The commit is aborted on purpose, because otherwise what got committed would differ from what I reviewed and staged. The fixes sit unstaged in my working tree. I review them with git diff, git add them, and commit again; the second run passes.

Go deeper:

The design principle is that a tool should never silently change what gets committed. A visible failure is the price of transparency.
To cut down this friction:
Format on save in the editor.
Run pre-commit run --all-files once after adding a new hook, so the whole repo is fixed in one commit instead of piecemeal.

From my build: the first pre-commit run --all-files added missing final newlines to files like .gitkeep. I re-staged them, and the second run was all Passed.

Q8. If pre-commit already runs ruff and gitleaks, why does CI run them again?

Answer: Local hooks give fast feedback, but they're optional. Anyone can skip them with --no-verify or SKIP=, and they don't run at all if they were never installed, or for edits made in GitHub's web UI or by bots. CI runs in a clean environment that no contributor controls. With branch protection, it's a required check, so nothing reaches main without passing it. Local catches mistakes cheaply; CI guarantees the rule.

Go deeper:

This is defence in depth, or "shift left, but gate right" in the brief's wording: find problems as early as possible, but enforce at a point nobody can skip.
CI gitleaks scans every commit in the PR, catching a secret added in commit 2 and deleted in commit 5. It's still in history.
A third layer sits server-side: GitHub secret scanning with push protection blocks known token formats at push time.

From my build: every hook in my config maps to a CI job planned for Week 2 (ruff, gitleaks); the local hook is just the early copy.

Step 6: gitleaks
Q9. Why does gitleaks' AWS key pattern use the characters 2–7 rather than 0–9?

Answer: The 16 characters after the AKIA prefix of an AWS access key ID are base32-encoded. The base32 alphabet is A–Z plus 2–7, which leaves out 0, 1, 8 and 9 so they can't be confused with O, I and B. Knowing the real format lets the rule be tight: it matches real keys and rejects lookalikes, which keeps false positives down. A scanner that flags too much gets ignored or bypassed.

Go deeper:

The prefix carries meaning too:
AKIA is a long-term IAM user key.
ASIA is a temporary STS credential.
The key ID encodes the AWS account ID, so even the ID alone, without the secret, leaks information.
Detection quality depends on the token format:
Tokens with a structured vendor prefix (ghp_ for GitHub, xoxb- for Slack) are easy to catch reliably.
Generic secrets like database passwords rely on entropy and keyword heuristics, which are noisier.
Two more filters reduce noise: an entropy threshold, and an allowlist for AWS's documentation example key.

From my build: my generated key (A–Z and 2–7 only) was blocked. AKIAIOSFODNN7EXAMPLE passed straight through because of the allowlist. I verified the rule in config/gitleaks.toml at my pinned tag.

Q10. What would a determined person do to get a secret past this hook, and which later control catches them?

Answer: Bypassing it is trivial: git commit --no-verify, SKIP=gitleaks, or never installing the hook. Evading detection is also possible: base64-encoding the key, splitting it across strings, an inline gitleaks:allow comment, or a secret in a format no rule covers. The next layers are:

CI gitleaks as a required check that the contributor can't skip
GitHub push protection, which rejects known token formats server-side at push time
code review

If a secret still lands, the response is to revoke and rotate immediately. Deleting it in a new commit leaves it in history, and public repos are scraped within minutes.

Go deeper:

The real defence is to not have long-lived secrets at all. Use short-lived credentials from OIDC:
GitHub Actions gets temporary cloud credentials per run.
cosign uses the same mechanism for keyless signing.
A leaked token that expires in an hour is worth very little.
Scanners reduce risk; they can't remove it. Plan for detection plus fast rotation, captured in a rotation runbook.

From my build: the hook blocked my fake key, but I could list three ways around it in a minute. That's why gitleaks also runs in CI (Week 2), and why my repo uses dummy test credentials only.

Step 7: branch protection
Q11. Why is "admins can bypass" dangerous on a one-person repo?

Answer: On a one-person repo, the admin is the only person who ever pushes. If admins bypass, the rules apply to nobody: protection exists in the settings but does nothing. The risk is mostly accidents, such as pushing to main from the wrong branch out of habit. Once CI is required, it also means pushing straight past red checks. Bot or token credentials with admin rights inherit the bypass too.

Go deeper:

The general principle: a control that exempts the most privileged actor protects against the least likely risk.
A setting that looks enabled but isn't enforced is worse than none, because you stop being careful.
If you need an escape hatch, make it explicit and visible: a named entry in the ruleset bypass list, or temporarily disabling the rule. Both show up in the audit log.
This is why I chose rulesets: no bypass unless someone is listed, versus classic protection where admins bypass unless you tick a box.

From my build: with an empty bypass list, my own direct push to main was rejected with GH013.

Q12. What attack or accident does blocking force pushes prevent?

Answer: A force push replaces the remote history with your local version, deleting any commits you don't have. The everyday accident: force-pushing from a stale local main erases everything merged since your last pull. The attack: merge a reviewed PR, then force-push different, unreviewed code over it. The history now shows something nobody reviewed, and the evidence is gone.

Go deeper:

In GitOps (Week 4), main is what gets deployed. Rewriting it changes production state and destroys the audit trail of what was deployed and when.
Images are tagged with git SHAs. Rewritten history leaves those tags pointing at commits that no longer exist on main, breaking traceability.
Recovery is unreliable: the lost commits exist only in the reflog of a machine that happened to have them.
Restricting deletion of main is the companion rule: it prevents deleting the branch outright.

From my build: git push --force origin main was refused by the ruleset.

Q13. Why does branch protection matter more once CI exists?

Answer: Branch protection is what turns CI from advice into a gate. Without it, a red check is a suggestion: I can merge anyway, or push directly to main and skip CI entirely, since CI runs on PRs. With required status checks, the merge button stays disabled until everything is green. That matters because everything downstream trusts main: the main workflow builds and publishes images from it, and Argo CD deploys it.

Go deeper:

It's a chain of trust: protection → required checks → main is always tested → automation can safely deploy from main. Remove the first link and the rest is meaningless.
Optional: "require branches to be up to date before merging" ensures checks ran against the latest main, not a stale base. It adds safety and friction.
Practical detail: a check only appears in the selection list after it has run once, which is why required checks come after the first CI PR.

From my build: Week 1 protection only forces PRs. In Week 2 I add the CI jobs as required checks, so a failing test blocks the merge (this is in the Week 2 gate).

Step 8: branches, PRs and Conventional Commits
Q14. Why does the PR title matter more than individual commit messages in your setup?

Answer: I squash-merge, so all the commits on a branch collapse into one commit on main, and the PR title becomes its message. That one line is what stays in history permanently: it's what git log and git blame show, and what release tooling parses to choose version numbers and write the changelog. The branch commits are still visible in the PR, but they never reach main. So the Conventional Commit format has to be right on the PR title above all.

Go deeper:

Set the repo's default squash commit message to the PR title (Settings → General → Pull Requests). Depending on the setting, GitHub may otherwise use a single commit's message instead.
Enforce the format where it matters: a CI check that validates the PR title is more useful than linting every work-in-progress commit.
The tradeoff with squash merging: clean, revertible history with one commit per change, but you lose the fine-grained branch history on main.

From my build: my learning-log PR became one docs: ... commit on main, matching its title.

Q15. Which version bump would feat(api)!: ... produce, and why?

Answer: A major bump, for example 1.4.0 → 2.0.0. In Conventional Commits, ! marks a breaking change, and tooling maps any breaking change to a major version whatever the type. SemVer defines major as "an incompatible API change". For example, if I make the Idempotency-Key header mandatory, existing clients that don't send it start failing. Consumers pinned to 1.x won't auto-upgrade into that break.

Go deeper:

The mapping is: fix → patch, feat → minor, ! or a BREAKING CHANGE: footer → major.
Before 1.0.0, SemVer treats anything as unstable, and tools like release-please can be configured to bump the minor version instead for breaking changes.
The senior point is to avoid breaking changes in the first place:
Version the API (/v2) and run both versions in parallel.
Use expand/contract for database schemas.
The brief does this for events: a breaking change publishes v2 alongside v1 until consumers migrate.

From my build: my API is still 0.x, but the contract rules are already in place (the brief's §8.6 event versioning), so I know where a breaking change would go.

Q16. Why is --force-with-lease safe on a feature branch but blocked on main?

Answer: --force-with-lease is a conditional force push. It only overwrites the remote branch if the remote is still at the commit I last fetched. If someone else pushed in the meantime (a colleague, me from another machine, or a bot like Renovate), the push is refused instead of deleting their work. On my own feature branch, rewriting history after a rebase is normal, and the lease guards against accidents. On main, the ruleset blocks any history rewrite, with or without a lease. The server can't know my intent, and shared, deployed history must never be rewritten.

Go deeper:

The gap in the lease: it checks against my remote-tracking ref. If something fetches in the background (many IDEs auto-fetch), my ref updates to include the other person's commits without me merging them. The lease is then satisfied, and I'd overwrite their work.
--force-if-includes (Git 2.30+) closes that gap by also checking that my branch actually includes what I fetched.
Plain --force should never be the default. Aliasing git pushf to push --force-with-lease --force-if-includes is a common habit.

From my build: after rebasing a feature branch onto an updated main, git push --force-with-lease succeeded. The same push to main was rejected<!--  -->.
