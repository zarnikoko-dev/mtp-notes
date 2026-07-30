# Performance & UX Fixes

Summary of frontend optimizations across **Blog**, **Course quiz**, and **Thematic groups**.

---

## 1. Blog

### Assessment submit
- Removed flash-cookie writes on final submit to avoid Next.js soft page refresh under the open quiz dialog.
- Success message is returned from the server action and shown in the dialog client-side.
- Right-answers rendering uses `startTransition` and memoized sanitized HTML.

### Comments
- Replaced unbounded `limit: 1000` with pagination (20 per page + Load More).
- Create / edit / delete / hide update the local list instead of full SWR refetch.
- Lazy-load comment edit form (`next/dynamic`).

### Other
- Fixed MUI `Portal` infinite re-render loop (stable container for Submit button).

---

## 2. Course quiz

**Affected:** Short Answer, Long Answer, Assignment

- Removed `cookies().set` / `setFlashMessage` after successful submit.
- Actions return `{ success, message, type }`.
- Forms show success via in-form `AlertWithCloseIcon`.
- Avoids soft-refresh of the heavy quiz detail page (`questions` + course tree).

**Unchanged:** True/False, Multiple Choice, Matching, Rearrange, Blank (check-answer only; no cookie soft-refresh).

---

## 3. Thematic groups

### Data fetching
- Slimmed feed RSC include (dropped unused `posts` on feed page).
- Leaner post list include: reactions + poll options/votes (no nested `post_comments` or poll vote `.user` on feed).
- Capped list limits (removed `limit: 999999`); feed/events page size ~20.
- Parallelized group detail + rules fetch where applicable.

### Feed UI
- Stable list keys: `key={post.id}`.
- Softer `resetPosts` (no empty wipe / unnecessary EventList remount).
- Lazy comment composer, Rich TextEditor, and ShareThis on posts.

### Events tab / create modal bugs
- No stale newsfeed posts while switching to Events; show loading until events data matches the tab.
- Badge no longer flashes `99+` from newsfeed `meta.total`.
- Stabilized EventList SWR key (`event_date_time` memoized per minute).
- Create-post Poll radio no longer remounts `FormSubmitListener` / refreshes the events sidebar.
  
