# Auto-updating "Latest Posts" section

## Goal
Keep the profile README fresh by automatically listing the most recent blog posts
from the portfolio site, updated on a schedule via GitHub Actions — no manual edits.

## What to build
1. Add a **Latest Posts** section to `README.md` (place it just after the `### Writing`
   section) delimited by these exact marker comments so an action can fill it:
   ```
   ### Latest Posts
   <!-- BLOG-POST-LIST:START -->
   <!-- BLOG-POST-LIST:END -->
   ```
2. Add a GitHub Actions workflow at `.github/workflows/blog-post-workflow.yml` that:
   - runs on a daily schedule (`cron`) and on manual `workflow_dispatch`;
   - uses the community action `gautamkrishnar/blog-post-workflow` to pull the latest
     posts from the site feed `https://hoshank.vercel.app/rss.xml`
     (fall back to `/feed.xml` if that is the site's feed path);
   - writes up to 5 items between the BLOG-POST-LIST markers;
   - commits the update back to the default branch.

## Constraints
- Do NOT remove or reword existing README content — only insert the new section + markers.
- Keep the existing centered header, badges, and all current sections intact.
- The workflow must have `permissions: contents: write` so it can commit.

## Acceptance (objective)
- `.github/workflows/blog-post-workflow.yml` exists and references
  `gautamkrishnar/blog-post-workflow`.
- `README.md` contains both `<!-- BLOG-POST-LIST:START -->` and
  `<!-- BLOG-POST-LIST:END -->`.
