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
