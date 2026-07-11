# Auto-updating "Latest Posts" section

## Goal
Automatically list the most recent blog posts from the portfolio site in the
profile README, refreshed on a schedule — no manual edits.

## What to build
1. Add a **Latest Posts** section to `README.md` just after `### Writing`, delimited by:
   ```
   ### Latest Posts
   <!-- BLOG-POST-LIST:START -->
   <!-- BLOG-POST-LIST:END -->
   ```
2. Add `.github/workflows/blog-post-workflow.yml` that:
   - runs on a daily `cron` and on `workflow_dispatch`;
   - uses `gautamkrishnar/blog-post-workflow` reading `https://hoshank.vercel.app/rss.xml`
     (fall back to `/feed.xml`);
   - writes up to 5 items between the markers and commits back to the default branch;
   - has `permissions: contents: write`.

## Constraints
- Only insert the new section + markers; do not remove/reword existing README content.

## Acceptance
- `.github/workflows/blog-post-workflow.yml` exists and references `gautamkrishnar/blog-post-workflow`.
- `README.md` contains `<!-- BLOG-POST-LIST:START -->` and `<!-- BLOG-POST-LIST:END -->`.
