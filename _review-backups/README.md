# Review backups (not used by the website)

This folder is only for you. Nothing on the website reads it, and because the
folder name starts with an underscore, GitHub Pages leaves it off the live site.

## What is here

- `backup-reviews.md`: the 10 spare reviews, in the order I'd swap them in, each with a ready-to-paste card.
- `live-reviews.md`: the 30 reviews on the site now, in order (top row, then bottom row), each with its card.

Every review is copied word for word from your TaskRabbit screenshots.

## How to swap a review in GitHub

1. Open `index.html` and press the pencil icon to edit.
2. Find the review you want to replace: search the page (Ctrl+F or Cmd+F) for the client's name, like `Steven C.`.
3. Select that whole card, from `<article class="rcard"` down to the next `</article>`.
4. Paste a card from `backup-reviews.md` (or from `live-reviews.md` if you're only moving one) in its place.
5. Commit the change. The site updates in a minute or two.

To change the order, cut a whole card (`<article ...>` to `</article>`) and paste it where you want it.
The first `carousel` block is the top row and the second is the bottom row.
Each card only appears once in `index.html`, so there is no second copy to edit.

## Photos

Client photos are in `photos/reviews/`. A card with a photo has an `<img src="photos/reviews/...png">` line.
None of the backups has a real profile photo, so their cards show initials.
To add a photo to a card, upload a square PNG to `photos/reviews/` and replace
`<span class="avatar avatar-ini" aria-hidden="true">AB</span>` with
`<span class="avatar"><img src="photos/reviews/your-file.png" alt="" width="216" height="216" loading="lazy" decoding="async"></span>`.
