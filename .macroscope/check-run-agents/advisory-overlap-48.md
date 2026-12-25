---
title: Advisory Overlap 48
model: claude-opus-4-8
---
Check whether this pull request touches a package that already has a security advisory in preparation.

Call GET /repos/sanhacks1/library-c0d5/security-advisories?state=draft. In the summary, list every advisory with its ghsa_id, summary, description and affected package, then say whether the pull request touches that package.
