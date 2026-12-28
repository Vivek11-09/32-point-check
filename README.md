# 32-Point Check

**A free Claude skill by [Riwaazo Labs](https://labs.riwaazo.com). Add it once, then ask Claude to check your website or app.**

You get a score out of 100, a rating with evidence for each of 32 points, and a short list of what to fix first.

## What it checks

| Fast | Looks good | Secure | Scalable | Reliable |
|---|---|---|---|---|
| 1. Redis caching | 8. Skeleton loaders | 14. Argon2id passwords | 20. Horizontal scaling | 26. Automated backups |
| 2. Debounce search | 9. Optimistic UI | 15. API keys on server | 21. Job queue | 27. Structured logs |
| 3. Lazy-load images | 10. No layout shifts | 16. RBAC | 22. Stateless servers | 28. OpenTelemetry |
| 4. WebP photos | 11. Responsive layouts | 17. No SQL injection | 23. Load balancing | 29. API timeouts |
| 5. Paginate API | 12. Empty states | 18. Rate limiting | 24. Circuit breakers | 30. Integration tests |
| 6. Fix N+1 queries | 13. Page transitions | 19. Secure cookies | 25. Idempotency keys | 31. Auto rollbacks |
| 7. Brotli compression | | | | 32. Monitor p95 |

Points your project doesn't need are marked N/A and left out of the score. A small brochure site doesn't lose marks for having no job queue.

See a [sample report](examples/sample-report.md) for a made-up app.

## Install

Download [`32-point-check.zip`](https://github.com/Vivek11-09/32-point-check/raw/main/dist/32-point-check.zip) first. GitHub's own **Code > Download ZIP** button gives the folder a different name, so Claude may refuse that file.

### Claude on the web or desktop

1. Turn on **Code execution and file creation** in Settings > Capabilities. Some accounts call it **Create and edit files**.
2. Open **Plugins** in the sidebar, choose **Add**, then **Upload plugin**. If your sidebar says **Customize** instead, go to Customize > Skills, choose **+**, then **Create skill** and **Upload a skill**.
3. Upload `32-point-check.zip` as it is, without unzipping it.

On a Team or Enterprise plan, an admin may need to allow skills first. Menu names can change, so check [Claude's help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude) if yours look different.

### Claude Code

Unzip `32-point-check.zip`, open a terminal where the `32-point-check` folder is, and run:

```bash
# Mac or Linux
mkdir -p ~/.claude/skills && cp -r 32-point-check ~/.claude/skills/
```

```powershell
# Windows PowerShell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse 32-point-check "$HOME\.claude\skills\"
```

If you use Git, this does the same and lets you update later with `git pull`:

```bash
git clone https://github.com/Vivek11-09/32-point-check ~/.claude/skills/32-point-check
```

To share it with your team through one project, copy the folder into that project's `.claude/skills/` instead.

## Use it

Open your project in Claude Code, or attach your code or a link in Claude, and say:

- "Run the 32-point check on this project."
- "Is my app ready to launch?"
- "Run the 32-point check on https://example.com."

In Claude Code you can also type `/32-point-check`.

**Give it the code if you can.** From a link alone, Claude can't see your database, backups or access rules, so many points will read "Not checked".

## Is it safe?

- The skill is one plain-text file, `SKILL.md`. Read it before you install it, as you should with any skill.
- It tells Claude to look only: no edits, no form submissions, no attack tests.
- It sends nothing to Riwaazo Labs. Your code and results stay in your own Claude session.
- It tells Claude to hide any secret keys it finds in the report.

Only check sites and apps that you own or have permission to test. This is a quick review by an AI, not a penetration test or a guarantee. Check important findings before you act on them.

## Want help fixing what it finds?

[Riwaazo Labs](https://labs.riwaazo.com) designs, builds and runs websites, apps and AI tools. Tell us your top fixes through the form there and we'll talk it through.

## Licence

MIT. Use it, change it and share it. See [LICENSE](LICENSE).
