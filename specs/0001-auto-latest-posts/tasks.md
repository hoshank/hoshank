# Tasks

- [x] Insert the BLOG-POST-LIST markers after Writing in README.md
- [x] Add .github/workflows/blog-post-workflow.yml (daily cron + workflow_dispatch, contents:write)
- [x] Point the action at the site RSS, cap at 5 posts

## Deviations from spec.md

- No `### Latest Posts` heading. The README was compacted to a half-A4 target, and a
  sixth heading did not survive that; the markers sit directly under the **Writing**
  line instead. Acceptance criterion (markers present) still holds.
- Feed URL confirmed as `https://hoshank.vercel.app/rss.xml` (200). `/feed.xml`,
  `/index.xml` and `/posts/rss.xml` all 404, so no fallback is configured.
- Template set to `- [$title]($url) — $date` so entries render as a bullet list.
