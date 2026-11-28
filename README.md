# Fancy Brigade Finale Scoring

Judge and admin pages for the Philadelphia Mummers Fancy Brigade Finale, served with GitHub Pages.
Scores are saved by a Google Apps Script back end (address in `config.js`).

- Judge page: `https://cnaimoli.github.io/fancy-brigade-scoring/?judge=costume-a` (judges open it from their station QR card)
- Admin page: `https://cnaimoli.github.io/fancy-brigade-scoring/admin.html?key=…`

This repo holds only the pages. The Google script, settings and admin password live elsewhere.

## Theme write-ups

`themes/<club>.pdf`: one PDF per club, shown before each club and from the scoresheet's Theme button. Replace a placeholder by saving the real PDF over it with the same name and pushing.

PDF.js (Mozilla, Apache 2.0 license) is in `vendor/`.
