# 🕹️ Arcade Prompt & Play

Public home page for the workshop's browser games: **https://crisai2026.github.io/Arcade-Prompt-Play/**

A Netflix-style page: a featured game at the top, a search box with filters, and rows of games
(Workshop favourites, Play on your phone, Learn while you play, Calm & cozy, Action & adventure,
Fresh from the workshop). Tapping a game opens its card with what it is, how to play, controls and a Play button.

Everything is in `index.html` (no build step). The parts you may want to edit are at the top of the script:

- `CONFIG.featured`: the game shown in the big banner (repo name).
- `CONFIG.intro`: the line under the banner.
- `CONFIG.contactUrl`: a contact link; leave it empty to hide the "Want to know more" box.
- `CONFIG.likes`: the like hearts. Totals are kept in a small Supabase database (only a number per game, nothing about
  the people who click). `url` and `key` are the project URL and its **publishable** key, which is meant to be public;
  never put a secret / service_role key here. `mostLikedMin` = how many likes in total before the "❤️ Most liked" row
  appears; `mostLikedSize` = how many games it shows. If the database doesn't answer, the hearts hide and the page works as usual.
- `CONFIG.parents`: the short line for parents under the intro.
- `CONFIG.poll`: the anonymous poll for parents (same Supabase project, table `poll_votes`, function `vote`).
  It only counts how many people choose each option; nothing about who answered is stored. `options` have an `id`
  (lowercase, dashes) and a `label`; changing a label is fine, changing an id starts that option at 0. To ask a new
  question, give the poll a new `id`. `afterRow` = after how many rows it appears; `showResults` = show the bars after answering.
- `ROWS`: each row's title, subtitle and list of games (repo names), in order.
- `GAMES`: one block per game:
  - `repo`, `name`, `emoji`, `color` (two colors for the cover)
  - `tags`: filter buttons (3d, action, sim, adventure, platform, rpg, calm, puzzle, strategy, rhythm, 2p)
  - `status`: `"polished"` or `"prototype"`
  - `device`: `"phone"` (phone and computer) or `"computer"`
  - `time`, `genre`, `line` (one short line), `what` (2–3 sentences), `how` (steps), `controls`
  - `play`: `"auto"` = https://crisai2026.github.io/&lt;repo&gt;/ (needs GitHub Pages turned on in that repo)
  - `hidden: true` to hide a game without deleting it
- `TAGS`: the labels of the filter buttons.

The page checks by itself which games are published on GitHub Pages and greys out the Play button of the ones that aren't.
